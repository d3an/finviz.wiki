## Views

### [Overview Screener View](https://finviz.com/screener.ashx?v=110)
```go
df := GetScreenerData(NewClient(), &OverviewScreenerView{}, &map[string]interface{}{
    "signal": AllStocks,
    "filters": []FilterInterface{
        ExchangeFilter(NYSE),
        PriceFilter(PriceOver5),
        IndexFilter(SP500),
    },
    "general_order": Descending,
    "specific_order": Volume,
})
```

### [Valuation Screener View](https://finviz.com/screener.ashx?v=120)
```go
df := GetScreenerData(NewClient(), &ValuationScreenerView{}, &map[string]interface{}{
    "signal": AllStocks,
    "filters": []FilterInterface{
        ExchangeFilter(NYSE),
        PriceFilter(PriceOver5),
        IndexFilter(SP500),
    },
    "general_order": Descending,
    "specific_order": Volume,
})
```

### [Ownership Screener View](https://finviz.com/screener.ashx?v=130)
```go
df := GetScreenerData(NewClient(), &OwnershipScreenerView{}, &map[string]interface{}{
    "signal": AllStocks,
    "filters": []FilterInterface{
        ExchangeFilter(NYSE),
        PriceFilter(PriceOver5),
        IndexFilter(SP500),
    },
    "general_order": Descending,
    "specific_order": Volume,
})
```

### [Performance Screener View](https://finviz.com/screener.ashx?v=140)
```go
df := GetScreenerData(NewClient(), &PerformanceScreenerView{}, &map[string]interface{}{
    "signal": AllStocks,
    "filters": []FilterInterface{
        ExchangeFilter(NYSE),
        PriceFilter(PriceOver5),
        IndexFilter(SP500),
    },
    "general_order": Descending,
    "specific_order": Volume,
})
```

### [Custom Screener View](https://finviz.com/screener.ashx?v=150)
```go
df := GetScreenerData(NewClient(), &CustomScreenerView{}, &map[string]interface{}{
    "signal": AllStocks,
    "filters": []FilterInterface{
        ExchangeFilter(NYSE),
        PriceFilter(PriceOver5),
        IndexFilter(SP500),
    },
    "general_order": Descending,
    "specific_order": Volume,
    "custom_columns": []string{"0", "1", "3", "Company", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22", "23", "shares Outstanding", "25", "26", "27", "28", "29", "30", "31", "32", "33", "34", "35", "36", "37", "38", "39", "40", "41", "42", "43", "44", "45", "46", "47", "48", "49", "50", "51", "52", "53", "54", "55", "56", "57", "58", "59", "60", "61", "62", "63", "64", "65", "66", "volume", "68", "69", "IPO Date"},
})
```

### [Financial Screener View](https://finviz.com/screener.ashx?v=160)
```go
df := GetScreenerData(NewClient(), &FinancialScreenerView{}, &map[string]interface{}{
    "signal": AllStocks,
    "filters": []FilterInterface{
        ExchangeFilter(NYSE),
        PriceFilter(PriceOver5),
        IndexFilter(SP500),
    },
    "general_order": Descending,
    "specific_order": Volume,
})
```

### [Technical Screener View](https://finviz.com/screener.ashx?v=170)
```go
df := GetScreenerData(NewClient(), &TechnicalScreenerView{}, &map[string]interface{}{
    "signal": AllStocks,
    "filters": []FilterInterface{
        ExchangeFilter(NYSE),
        PriceFilter(PriceOver5),
        IndexFilter(SP500),
    },
    "general_order": Descending,
    "specific_order": Volume,
})
```

### [Charts Screener View](https://finviz.com/screener.ashx?v=210)
```go
df := GetScreenerData(NewClient(), &ChartsScreenerView{}, &map[string]interface{}{
    "signal": AllStocks,
    "filters": []FilterInterface{
        ExchangeFilter(NYSE),
        PriceFilter(PriceOver5),
        IndexFilter(SP500),
    },
    "general_order": Descending,
    "specific_order": Volume,
    "chart_type": Candle,
    "timeframe": Weekly,
})
```

### [Basic Screener View](https://finviz.com/screener.ashx?v=310)
```go
df := GetScreenerData(NewClient(), &BasicScreenerView{}, &map[string]interface{}{
    "signal": AllStocks,
    "filters": []FilterInterface{
        ExchangeFilter(NYSE),
        PriceFilter(PriceOver5),
        IndexFilter(SP500),
    },
    "general_order": Descending,
    "specific_order": Volume,
    "chart_type": Candle,
    "timeframe": Weekly,
})
```

### [News Screener View](https://finviz.com/screener.ashx?v=320)
```go
df := GetScreenerData(NewClient(), &NewsScreenerView{}, &map[string]interface{}{
    "signal": AllStocks,
    "filters": []FilterInterface{
        ExchangeFilter(NYSE),
        PriceFilter(PriceOver5),
        IndexFilter(SP500),
    },
    "general_order": Descending,
    "specific_order": Volume,
    "chart_type": Candle,
    "timeframe": Weekly,
})
```

### [Description Screener View](https://finviz.com/screener.ashx?v=330)
```go
df := GetScreenerData(NewClient(), &DescriptionScreenerView{}, &map[string]interface{}{
    "signal": AllStocks,
    "filters": []FilterInterface{
        ExchangeFilter(NYSE),
        PriceFilter(PriceOver5),
        IndexFilter(SP500),
    },
    "general_order": Descending,
    "specific_order": Volume,
    "chart_type": Candle,
    "timeframe": Weekly,
})
```

### [Snapshot Screener View](https://finviz.com/screener.ashx?v=340)
```go
df := GetScreenerData(NewClient(), &SnapshotScreenerView{}, &map[string]interface{}{
    "signal": AllStocks,
    "filters": []FilterInterface{
        ExchangeFilter(NYSE),
        PriceFilter(PriceOver5),
        IndexFilter(SP500),
    },
    "general_order": Descending,
    "specific_order": Volume,
    "chart_type": Candle,
    "timeframe": Weekly,
})
```

### [TA Screener View](https://finviz.com/screener.ashx?v=350)
```go
df := GetScreenerData(NewClient(), &TAScreenerView{}, &map[string]interface{}{
    "signal": AllStocks,
    "filters": []FilterInterface{
        ExchangeFilter(NYSE),
        PriceFilter(PriceOver5),
        IndexFilter(SP500),
    },
    "general_order": Descending,
    "specific_order": Volume,
    "chart_type": Candle,
    "timeframe": Weekly,
})
```

### [Tickers Screener View](https://finviz.com/screener.ashx?v=410)
```go
df := GetScreenerData(NewClient(), &TickersScreenerView{}, &map[string]interface{}{
    "signal": AllStocks,
    "filters": []FilterInterface{
        ExchangeFilter(NYSE),
        PriceFilter(PriceOver5),
        IndexFilter(SP500),
    },
    "general_order": Descending,
    "specific_order": Volume,
})
```

### [Bulk Screener View](https://finviz.com/screener.ashx?v=510)
```go
df := GetScreenerData(NewClient(), &BulkScreenerView{}, &map[string]interface{}{
    "signal": AllStocks,
    "filters": []FilterInterface{
        ExchangeFilter(NYSE),
        PriceFilter(PriceOver5),
        IndexFilter(SP500),
    },
    "general_order": Descending,
    "specific_order": Volume,
})
```

### [Bulk-Full Screener View](https://finviz.com/screener.ashx?v=520)
```go
df := GetScreenerData(NewClient(), &BulkFullScreenerView{}, &map[string]interface{}{
    "signal": AllStocks,
    "filters": []FilterInterface{
        ExchangeFilter(NYSE),
        PriceFilter(PriceOver5),
        IndexFilter(SP500),
    },
    "general_order": Descending,
    "specific_order": Volume,
})
```

## Signals

The signals are defined [here](https://github.com/d3an/finviz/wiki/Signal-Types).

***

## Order

There are two main `General Order` types:

- `Ascending`
- `Descending`

The default General Order is `Ascending`.

For more details on `Specific Order` types, click [here](https://github.com/d3an/finviz/wiki/Specific-Order).

***

## Filters
`Filters` are the primary parameters used to modify a screen.
Each filter has an array of default options provided by Finviz.

Initializing a filter with a default value:
```go
industry := IndustryFilter(Gold)
```

Initializing a filter with multiple default values:
```go
industry := IndustryFilter(Gold, Silver, Steel)
```

If Finviz supports a filter option that is not currently available in the default list, it can still be used.
The custom value passed to the filter must be the same as the value passed in the Finviz screen url. For the following example, the Finviz screen url would contain the parameter `exch_virtualreality`. Thus, `virtualreality` must be passed to the filter as shown below.


Initializing a filter with a custom value (if its valid):
```go
industry := IndustryFilter("virtualreality")
```

Each filter handles its own URL generation. Users only need to state the filter value they want to use, i.e. `NYSE`, `OMUnder80`, `Price10PercentBelowSMA200`. The values of the default 60+ filters provided by Finviz have already been defined as constants in `filters.go`.

All registered filters are documented below.

### [Descriptive Filters](https://github.com/d3an/finviz/wiki/Descriptive-Filters)
### [Fundamental Filters](https://github.com/d3an/finviz/wiki/Fundamental-Filters)
### [Technical Filters](https://github.com/d3an/finviz/wiki/Technical-Filters)