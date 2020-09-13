Calls query code:

> `let
>     Source = Json.Document(Web.Contents( "https://query1.finance.yahoo.com/v7/finance/options/" & Table.TransformColumnTypes(Csv.Document(File.Contents("K:\ticker.csv"),[Delimiter=";", Columns=1, Encoding=1250, QuoteStyle=QuoteStyle.None]),{{"Column1", type text}}){0}[Column1])),
>     optionChain = Source[optionChain],
>     result = optionChain[result],
>     result1 = result{0},
>     expirationDatesEpoch = result1[expirationDates],
>     #"Converted to Table" = Table.FromList(expirationDatesEpoch, Splitter.SplitByNothing(), null, null, ExtraValues.Error),
>     #"Renamed Columns" = Table.RenameColumns(#"Converted to Table",{{"Column1", "Epoch"}}),
>     #"Added Custom" = Table.AddColumn(#"Renamed Columns", "Expiry Date", each #datetime(1970,1,1,0,0,0)+#duration(0,0,[Epoch]/60, 0)),
>     #"Changed Type" = Table.TransformColumnTypes(#"Added Custom",{{"Expiry Date", type date}, {"Epoch", type text}}),
>     #"Json" = Table.AddColumn(#"Changed Type", "responseJson", each Json.Document(Web.Contents("https://query1.finance.yahoo.com/v7/finance/options/" & Table.TransformColumnTypes(Csv.Document(File.Contents("K:\ticker.csv"),[Delimiter=";", Columns=1, Encoding=1250, QuoteStyle=QuoteStyle.None]),{{"Column1", type text}}){0}[Column1] & "?date=" & [Epoch]))),
>     #"Expanded responseJson" = Table.ExpandRecordColumn(Json, "responseJson", {"optionChain"}, {"responseJson.optionChain"}),
>     #"Expanded responseJson.optionChain" = Table.ExpandRecordColumn(#"Expanded responseJson", "responseJson.optionChain", {"result"}, {"responseJson.optionChain.result"}),
>     #"Expanded responseJson.optionChain.result" = Table.ExpandListColumn(#"Expanded responseJson.optionChain", "responseJson.optionChain.result"),
>     #"Expanded responseJson.optionChain.result1" = Table.ExpandRecordColumn(#"Expanded responseJson.optionChain.result", "responseJson.optionChain.result", {"options"}, {"responseJson.optionChain.result.options"}),
>     #"Expanded responseJson.optionChain.result.options" = Table.ExpandListColumn(#"Expanded responseJson.optionChain.result1", "responseJson.optionChain.result.options"),
>     #"Expanded responseJson.optionChain.result.options1" = Table.ExpandRecordColumn(#"Expanded responseJson.optionChain.result.options", "responseJson.optionChain.result.options", {"calls"}, {"responseJson.optionChain.result.options.calls"}),
>     #"Expanded responseJson.optionChain.result.options.calls" = Table.ExpandListColumn(#"Expanded responseJson.optionChain.result.options1", "responseJson.optionChain.result.options.calls"),
>     #"Expanded responseJson.optionChain.result.options.calls1" = Table.ExpandRecordColumn(#"Expanded responseJson.optionChain.result.options.calls", "responseJson.optionChain.result.options.calls", {"contractSymbol", "strike", "lastPrice", "bid", "ask", "impliedVolatility", "inTheMoney"}, {"contractSymbol", "strike", "lastPrice", "bid", "ask", "impliedVolatility", "inTheMoney"}),
>     #"Changed Type1" = Table.TransformColumnTypes(#"Expanded responseJson.optionChain.result.options.calls1",{{"contractSymbol", type text}, {"strike", type number}, {"lastPrice", type number}, {"bid", type number}, {"ask", type number}, {"impliedVolatility", Percentage.Type}, {"inTheMoney", type logical}})
> in
>     #"Changed Type1"`

Puts query code:

> `let
>     Source = Json.Document(Web.Contents( "https://query1.finance.yahoo.com/v7/finance/options/" & Table.TransformColumnTypes(Csv.Document(File.Contents("K:\ticker.csv"),[Delimiter=";", Columns=1, Encoding=1250, QuoteStyle=QuoteStyle.None]),{{"Column1", type text}}){0}[Column1])),
>     optionChain = Source[optionChain],
>     result = optionChain[result],
>     result1 = result{0},
>     expirationDatesEpoch = result1[expirationDates],
>     #"Converted to Table" = Table.FromList(expirationDatesEpoch, Splitter.SplitByNothing(), null, null, ExtraValues.Error),
>     #"Renamed Columns" = Table.RenameColumns(#"Converted to Table",{{"Column1", "Epoch"}}),
>     #"Added Custom" = Table.AddColumn(#"Renamed Columns", "Expiry Date", each #datetime(1970,1,1,0,0,0)+#duration(0,0,[Epoch]/60, 0)),
>     #"Changed Type" = Table.TransformColumnTypes(#"Added Custom",{{"Expiry Date", type date}, {"Epoch", type text}}),
>     #"Json" = Table.AddColumn(#"Changed Type", "responseJson", each Json.Document(Web.Contents("https://query1.finance.yahoo.com/v7/finance/options/" & Table.TransformColumnTypes(Csv.Document(File.Contents("K:\ticker.csv"),[Delimiter=";", Columns=1, Encoding=1250, QuoteStyle=QuoteStyle.None]),{{"Column1", type text}}){0}[Column1] & "?date=" & [Epoch]))),
>     #"Expanded responseJson" = Table.ExpandRecordColumn(Json, "responseJson", {"optionChain"}, {"responseJson.optionChain"}),
>     #"Expanded responseJson.optionChain" = Table.ExpandRecordColumn(#"Expanded responseJson", "responseJson.optionChain", {"result"}, {"responseJson.optionChain.result"}),
>     #"Expanded responseJson.optionChain.result" = Table.ExpandListColumn(#"Expanded responseJson.optionChain", "responseJson.optionChain.result"),
>     #"Expanded responseJson.optionChain.result1" = Table.ExpandRecordColumn(#"Expanded responseJson.optionChain.result", "responseJson.optionChain.result", {"options"}, {"responseJson.optionChain.result.options"}),
>     #"Expanded responseJson.optionChain.result.options" = Table.ExpandListColumn(#"Expanded responseJson.optionChain.result1", "responseJson.optionChain.result.options"),
>     #"Expanded responseJson.optionChain.result.options1" = Table.ExpandRecordColumn(#"Expanded responseJson.optionChain.result.options", "responseJson.optionChain.result.options", {"puts"}, {"responseJson.optionChain.result.options.puts"}),
>     #"Expanded responseJson.optionChain.result.options.puts" = Table.ExpandListColumn(#"Expanded responseJson.optionChain.result.options1", "responseJson.optionChain.result.options.puts"),
>     #"Expanded responseJson.optionChain.result.options.puts1" = Table.ExpandRecordColumn(#"Expanded responseJson.optionChain.result.options.puts", "responseJson.optionChain.result.options.puts", {"contractSymbol", "strike", "lastPrice", "bid", "ask", "impliedVolatility", "inTheMoney"}, {"contractSymbol", "strike", "lastPrice", "bid", "ask", "impliedVolatility", "inTheMoney"}),
>     #"Changed Type1" = Table.TransformColumnTypes(#"Expanded responseJson.optionChain.result.options.puts1",{{"contractSymbol", type text}, {"strike", type number}, {"lastPrice", type number}, {"bid", type number}, {"ask", type number}, {"impliedVolatility", Percentage.Type}, {"inTheMoney", type logical}})
> in
>     #"Changed Type1"`

Chain query code (the combination of the above):

> `let    
>     Source = Table.NestedJoin(Calls, {"Epoch", "strike"}, Puts, {"Epoch", "strike"}, "Puts", JoinKind.Inner),
>     #"Expanded Puts" = Table.ExpandTableColumn(Source, "Puts", {"Epoch", "Expiry Date", "contractSymbol", "strike", "lastPrice", "bid", "ask", "impliedVolatility", "inTheMoney"}, {"Puts.Epoch", "Puts.Expiry Date", "Puts.contractSymbol", "Puts.strike", "Puts.lastPrice", "Puts.bid", "Puts.ask", "Puts.impliedVolatility", "Puts.inTheMoney"}),
>     #"Inserted Multiplication" = Table.AddColumn(#"Expanded Puts", "Multiplication", each List.Product({[impliedVolatility], [Puts.impliedVolatility]}), type number),
>     #"Removed Columns" = Table.RemoveColumns(#"Inserted Multiplication",{"Multiplication"}),
>     #"Reordered Columns" = Table.ReorderColumns(#"Removed Columns",{"inTheMoney", "strike", "bid", "ask", "lastPrice", "impliedVolatility", "Puts.bid", "Puts.ask", "Puts.lastPrice", "Puts.impliedVolatility"}),
>     #"Calculated Power" = Table.TransformColumns(#"Reordered Columns",{{"inTheMoney", each Number.From(_), type number}})
> in
>     #"Calculated Power"`