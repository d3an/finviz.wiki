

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