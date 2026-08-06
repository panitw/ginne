# Data Source Recommendations for Ginne Trading System

**Date:** August 6, 2026  
**Context:** Addressing concerns about untrustworthy data sources and lack of corporate action adjustments (stock splits, dividends, etc.)

---

## Current Data Sources Analysis

Based on the codebase review, Ginne currently uses:

### 1. **set-data-reader** (Current Primary Source)
- **Type:** Custom web scraper from SET.or.th
- **Repository:** `git+https://github.com/panitw/set-data-reader.git`
- **Issues:**
  - ❌ Web scraping is fragile (breaks when website changes)
  - ❌ No documented corporate action adjustments
  - ❌ May violate SET's terms of service
  - ❌ No guaranteed data quality or accuracy
  - ❌ No official support

### 2. **Eikon/Refinitiv** (Alternative Plugin)
- **Type:** Professional data service (Thomson Reuters/LSEG)
- **Status:** Implemented but requires paid subscription
- ✅ High data quality with corporate action adjustments
- ✅ Professional-grade accuracy
- ❌ Very expensive ($1,000+ per month for full access)

---

## Recommended Data Sources

### 🏆 Option 1: SET SETSMART API (Official Source) - **RECOMMENDED**

**Official API from the Stock Exchange of Thailand**

#### Pros:
- ✅ **Official and trustworthy** - Direct from the exchange
- ✅ **Adjusted prices included** - `adjustedPriceFlag='Y'` parameter
- ✅ **Corporate action data** - Dedicated endpoint for splits, dividends, XD, XR, etc.
- ✅ **Historical data** - Coverage depends on subscription package
- ✅ **Legal compliance** - No ToS violations
- ✅ **Well-documented** - Official API specifications available

#### Pricing:
- **Free for SETSMART members** - Basic package may be free or low cost
- **Company Fundamental Data** - Free of charge for SETSMART members in 2024-2026
- **Reference Data & Corporate Actions** - Included in subscription

#### Key Endpoints:

```javascript
// EOD Price with Adjusted Flag
GET https://www.setsmart.com/api/listed-company-api/eod-price-by-symbol
Headers: { "api-key": "YOUR_API_KEY" }
Params: {
  symbol: "PTT",
  startDate: "2023-01-01",
  endDate: "2024-12-31",
  adjustedPriceFlag: "Y"  // 'Y' = adjusted, 'N' = not adjusted
}

// Corporate Actions
GET https://marketplace.set.or.th/api/public/reference-data/corporate-action
Headers: { "api-key": "YOUR_API_KEY" }
Params: {
  reportDate: "2024-01-01"
}
// Returns: Stock splits, dividends (XD), rights offerings (XR), 
// symbol changes, delistings, capital changes
```

#### How to Get Started:
1. Subscribe to SETSMART at [www.setsmart.com](https://www.setsmart.com)
2. Login and go to **Tools > API Service**
3. Generate your API key
4. Use API specifications from SET documentation

#### Implementation:
```javascript
// New plugin: src/plugins/source/SETSMART/plugin.js
class SETSMARTSource {
  async getData(symbol, startDate, endDate) {
    const response = await axios.get(
      'https://www.setsmart.com/api/listed-company-api/eod-price-by-symbol',
      {
        headers: { 'api-key': process.env.SETSMART_API_KEY },
        params: {
          symbol: symbol,
          startDate: moment(startDate).format('YYYY-MM-DD'),
          endDate: moment(endDate).format('YYYY-MM-DD'),
          adjustedPriceFlag: 'Y'  // Always use adjusted prices
        }
      }
    );
    return this.transformData(response.data);
  }
  
  async getCorporateActions(symbol, startDate) {
    // Fetch corporate action data for verification
    // Useful for understanding historical adjustments
  }
}
```

---

### 🥈 Option 2: Yahoo Finance (Free Alternative)

**Unofficial but reliable free data source**

#### Pros:
- ✅ **Completely free** - No API key required
- ✅ **Adjusted close prices** - Handles splits and dividends automatically
- ✅ **Thai stock support** - Use `.BK` suffix (e.g., `PTT.BK`, `AOT.BK`)
- ✅ **Decades of history** - Data back to IPO for most stocks
- ✅ **Battle-tested** - Used by thousands of developers globally
- ✅ **Multiple libraries available** - `yfinance` (Python), `yahoo-finance2` (Node.js)

#### Cons:
- ⚠️ **Unofficial API** - No SLA or guarantees
- ⚠️ **Rate limits** - Stay under ~2 requests/second
- ⚠️ **Can break** - Yahoo can change endpoints anytime
- ⚠️ **No tick/intraday history** - Only daily+ data for older dates

#### Implementation Options:

**Option A: Using yahoo-finance2 npm package (Recommended)**

```bash
npm install yahoo-finance2
```

```javascript
// src/plugins/source/YahooFinance/plugin.js
const yahooFinance = require('yahoo-finance2').default;

class YahooFinanceSource {
  async getData(symbol, startDate, endDate) {
    // Thai stocks use .BK suffix
    const yahooSymbol = `${symbol}.BK`;
    
    const result = await yahooFinance.historical(yahooSymbol, {
      period1: startDate,
      period2: endDate || new Date(),
      interval: '1d'
    });
    
    return result.map(item => ({
      d: new Date(item.date),
      o: item.open,
      h: item.high,
      l: item.low,
      c: item.adjClose,  // Use adjusted close!
      v: item.volume
    }));
  }
  
  async getLastData(symbol) {
    const yahooSymbol = `${symbol}.BK`;
    const quote = await yahooFinance.quote(yahooSymbol);
    
    return {
      d: new Date(quote.regularMarketTime),
      o: quote.regularMarketOpen,
      h: quote.regularMarketDayHigh,
      l: quote.regularMarketDayLow,
      c: quote.regularMarketPrice,
      v: quote.regularMarketVolume
    };
  }
}
```

**Option B: Direct API calls**

```javascript
const axios = require('axios');

async function getYahooData(symbol, startDate, endDate) {
  const yahooSymbol = `${symbol}.BK`;
  const period1 = Math.floor(startDate.getTime() / 1000);
  const period2 = Math.floor((endDate || new Date()).getTime() / 1000);
  
  const url = `https://query2.finance.yahoo.com/v8/finance/chart/${yahooSymbol}`;
  const response = await axios.get(url, {
    params: {
      period1,
      period2,
      interval: '1d',
      events: 'div,splits'  // Include dividend and split data
    },
    headers: {
      'User-Agent': 'Mozilla/5.0'
    }
  });
  
  const result = response.data.chart.result[0];
  const timestamps = result.timestamp;
  const quotes = result.indicators.quote[0];
  const adjClose = result.indicators.adjclose[0].adjclose;
  
  return timestamps.map((timestamp, i) => ({
    d: new Date(timestamp * 1000),
    o: quotes.open[i],
    h: quotes.high[i],
    l: quotes.low[i],
    c: adjClose[i],  // Adjusted close
    v: quotes.volume[i]
  }));
}
```

#### Rate Limiting Implementation:

```javascript
const Bottleneck = require('bottleneck');

// Limit to 2 requests per second
const limiter = new Bottleneck({
  minTime: 500,  // 500ms between requests
  maxConcurrent: 1
});

// Wrap your getData function
getData = limiter.wrap(getData);
```

---

### 🥉 Option 3: SET Marketplace API (Direct Access)

**Official SET API for real-time and historical data**

#### Pros:
- ✅ **Official source** - Direct from SET
- ✅ **Real-time & delayed data** - Both available
- ✅ **Corporate actions included** - Dedicated endpoints
- ✅ **IR Website Service** - For listed company integrations

#### Cons:
- ⚠️ **Requires API key registration**
- ⚠️ **May have usage fees** - Check pricing
- ⚠️ **More complex setup** - Additional authentication

#### Endpoints:

```javascript
// Real-time stock quote
GET https://marketplace.set.or.th/api/public/realtime-data/stock
Headers: { "api-key": "YOUR_API_KEY" }
Params: {
  stockSymbol: "PTT,AOT,KBANK"
}

// Delayed data (free alternative)
GET https://marketplace.set.or.th/api/public/delay-data/stock

// Security profile (next trading day)
GET https://marketplace.set.or.th/api/public/reference-data/security-profile

// Corporate actions
GET https://marketplace.set.or.th/api/public/reference-data/corporate-action
```

---

### Other Options (Not Recommended for Thai Stocks)

#### Alpha Vantage
- ❌ **Limited Thai stock coverage** - Primarily US markets
- ❌ **Only 25 requests/day** - Free tier too restrictive
- ⚠️ May not have SET stocks at all

#### Polygon.io / IEX Cloud / Finnhub
- ❌ **No Thai stock coverage** - US markets only

---

## Corporate Action Handling

### Why Adjusted Prices Matter

**Without adjustment:**
```
Date       | Raw Close | Event
2024-01-01 | 100.00   |
2024-06-01 | 100.00   | 2:1 Stock Split
2024-06-02 | 50.00    | (Price appears to drop 50%!)
```

**With adjustment:**
```
Date       | Adjusted Close | Event
2024-01-01 | 50.00         | (Retroactively adjusted)
2024-06-01 | 50.00         | 2:1 Stock Split
2024-06-02 | 50.00         | (True value unchanged)
```

### Types of Corporate Actions to Handle:

1. **Stock Splits** - Share division (e.g., 2:1, 3:1)
2. **Reverse Splits** - Share consolidation (e.g., 1:5)
3. **Dividends (XD)** - Cash dividend distributions
4. **Rights Offerings (XR)** - Additional share offerings
5. **Stock Dividends** - Dividend paid in shares
6. **Capital Changes** - Par value changes
7. **Symbol Changes** - Ticker symbol updates
8. **Mergers/Delistings** - Corporate restructuring

### Implementation Strategy:

```javascript
// Always use adjusted prices for backtesting
class DataProvider {
  async getData(symbol, startDate, endDate) {
    // Option 1: Use adjusted data from source
    const data = await this._srcPlugin.getAdjustedData(symbol, startDate, endDate);
    
    // Option 2: Manual adjustment (if source doesn't provide)
    const rawData = await this._srcPlugin.getData(symbol, startDate, endDate);
    const corporateActions = await this._srcPlugin.getCorporateActions(symbol, startDate);
    const adjustedData = this.applyAdjustments(rawData, corporateActions);
    
    return adjustedData;
  }
  
  applyAdjustments(data, actions) {
    // Apply split adjustments
    // Apply dividend adjustments
    // Return adjusted OHLCV data
  }
}
```

---

## Migration Plan

### Phase 1: Add Yahoo Finance Plugin (Quick Win)

**Estimated effort:** 2-4 hours

1. Install dependency:
   ```bash
   npm install yahoo-finance2 bottleneck
   ```

2. Create plugin:
   ```
   src/plugins/source/YahooFinance/plugin.js
   ```

3. Update config:
   ```json
   {
     "source": {
       "plugin": "YahooFinance"
     }
   }
   ```

4. Test with existing strategies

**Benefits:**
- ✅ Immediate access to adjusted prices
- ✅ Free and reliable
- ✅ No API key required
- ✅ Good for development and testing

### Phase 2: Add SETSMART Plugin (Production)

**Estimated effort:** 4-8 hours + API registration

1. Register for SETSMART API:
   - Subscribe at www.setsmart.com
   - Generate API key

2. Create plugin:
   ```
   src/plugins/source/SETSMART/plugin.js
   ```

3. Add environment variable:
   ```bash
   SETSMART_API_KEY=your_api_key_here
   ```

4. Implement corporate action tracking

5. Add data validation layer

**Benefits:**
- ✅ Official data source
- ✅ Legal compliance
- ✅ Best data quality
- ✅ Production-ready

### Phase 3: Hybrid Approach (Best of Both)

```javascript
// Use SETSMART for live trading
// Use Yahoo Finance as backup/validation

class HybridSource {
  constructor() {
    this.primary = new SETSMARTSource();
    this.backup = new YahooFinanceSource();
  }
  
  async getData(symbol, startDate, endDate) {
    try {
      return await this.primary.getData(symbol, startDate, endDate);
    } catch (error) {
      logger.warn(`SETSMART failed, falling back to Yahoo Finance: ${error.message}`);
      return await this.backup.getData(symbol, startDate, endDate);
    }
  }
}
```

---

## Testing Data Quality

### Verification Checklist

```javascript
// Test script: tools/verify-data-source.js

async function verifyDataSource(source, symbol) {
  console.log(`Testing ${symbol}...`);
  
  // 1. Check adjusted prices on split dates
  const splitDate = new Date('2023-06-01'); // Known split date for symbol
  const beforeSplit = await source.getData(symbol, 
    moment(splitDate).add(-30, 'days').toDate(),
    splitDate
  );
  const afterSplit = await source.getData(symbol,
    splitDate,
    moment(splitDate).add(30, 'days').toDate()
  );
  
  // Verify adjustment
  const priceRatioBefore = beforeSplit[beforeSplit.length-1].c / beforeSplit[0].c;
  console.log(`✓ Price consistency before split: ${priceRatioBefore}`);
  
  // 2. Check for gaps
  const data = await source.getData(symbol, 
    new Date('2023-01-01'), 
    new Date('2023-12-31')
  );
  
  const gaps = findDataGaps(data);
  if (gaps.length > 0) {
    console.warn(`⚠ Found ${gaps.length} data gaps`);
  } else {
    console.log(`✓ No data gaps found`);
  }
  
  // 3. Check data completeness
  const expectedFields = ['d', 'o', 'h', 'l', 'c', 'v'];
  const complete = data.every(row => 
    expectedFields.every(field => row[field] !== null && row[field] !== undefined)
  );
  console.log(`✓ Data completeness: ${complete ? 'PASS' : 'FAIL'}`);
  
  // 4. Validate OHLC relationships
  const validOHLC = data.every(row => 
    row.l <= row.o && row.o <= row.h &&
    row.l <= row.c && row.c <= row.h
  );
  console.log(`✓ OHLC validation: ${validOHLC ? 'PASS' : 'FAIL'}`);
}

// Test multiple sources
verifyDataSource(new YahooFinanceSource(), 'PTT');
verifyDataSource(new SETSMARTSource(), 'PTT');
```

---

## Recommended Configuration

### Development Environment

```json
{
  "source": {
    "plugin": "YahooFinance",
    "rateLimit": {
      "requestsPerSecond": 2
    }
  }
}
```

### Production Environment

```json
{
  "source": {
    "plugin": "SETSMART",
    "apiKey": "${SETSMART_API_KEY}",
    "adjustedPriceFlag": "Y",
    "fallback": {
      "plugin": "YahooFinance"
    }
  }
}
```

---

## Additional Resources

### Official Documentation
- [SETSMART API Landing Page](https://media.set.or.th/set/Documents/2023/Mar/SETSMART-API-Landing-Page.pdf)
- [Company Fundamental API Spec](https://media.set.or.th/set/Documents/2022/Oct/05_1_Company_Fundamental_Specification.pdf)
- [Reference Data & Corporate Actions](https://media.set.or.th/set/Documents/2022/Jul/02_1_Reference_Data_Specification.pdf)

### Python Alternatives (if considering migration)
- [`settfex`](https://github.com/lumduan/settfex) - Python library for SET/TFEX data
- [`yfinance`](https://github.com/ranaroussi/yfinance) - Yahoo Finance Python library

### Contact
- SET Data Products: Infoproducts@set.or.th
- SETSMART Support: www.setsmart.com

---

## Summary

### Immediate Action (This Week)
1. ✅ Implement Yahoo Finance plugin for development
2. ✅ Test adjusted price handling
3. ✅ Verify data quality with known corporate actions

### Short Term (This Month)
4. ✅ Register for SETSMART API
5. ✅ Implement SETSMART plugin
6. ✅ Create data verification tests
7. ✅ Update documentation

### Long Term (Next Quarter)
8. ✅ Implement hybrid approach with fallback
9. ✅ Add corporate action tracking database
10. ✅ Create data quality monitoring dashboard

**The recommended approach is to use SETSMART API as the primary source (official, adjusted prices, corporate actions) with Yahoo Finance as a free development/backup alternative.**

Both sources handle corporate actions properly, unlike the current `set-data-reader` web scraping approach.
