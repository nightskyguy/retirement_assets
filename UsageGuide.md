# Income Tax Planner: URL guide

Every setting on the [Income Tax Planner](standalone/IncomeTaxPlanner.html) can be set from the
page address, so a link can open the tool already filled in. That lets a spreadsheet build the link
from its own cells and give you a clickable way to see the same figures charted, and it lets a link
ask for a single result as a line of comma-separated numbers.

The planner is at `https://tools.netcitizen.us/standalone/IncomeTaxPlanner.html`. Everything after a
`?` is the parameter list, written `name=value` and joined by `&`:

```
https://tools.netcitizen.us/standalone/IncomeTaxPlanner.html?st=SGL&s=TX&yr=2026&wg=60000&ss=24000
```

Leave out any parameter you do not need and the page uses its default. The **Share** button on the
page writes a link like this for whatever is on screen, so the quickest way to learn the names is to
set the page up by hand, press Share, and read the address.

A plan kept with the page's **Save/Load** button holds these same parameters, and so does a file it
exports (under `payload`, each value as text). Loading it reads them the way a link is read, except
that any parameter the plan leaves out goes back to its default rather than keeping what was on
screen.

## Parameters

Amounts are plain numbers in dollars a year, with no `$` and no commas (`60000`, not `$60,000`).
Rates and percentages are plain numbers too (`2.5` means 2.5%).

### The household

| Name | Meaning | Values and default |
|---|---|---|
| `st` | Filing status | `MFJ` (married filing jointly, the default) or `SGL` (single) |
| `s` | State | Two-letter code in any case, default `CA`. See [state codes](#state-codes). A code the page does not have is reported as an error and never replaced by a default state. |
| `a1`, `a2` | Ages of the two taxpayers | Whole years, default 65 and 65. `a2` is ignored for `SGL`. An age of 65 or more brings the larger standard deduction and the OBBBA senior deduction. |
| `yr` | Tax year to show | The year of the tax tables (2026 at present) through that year plus 9 (2035). The first year is the default. Brackets and thresholds are inflated from the first year. |
| `in` | Annual bracket inflation, in percent | 0.5 to 6 in steps of 0.5, default 2.5 |

### Income that stays fixed while the chart sweeps ordinary income

| Name | Meaning | Values and default |
|---|---|---|
| `ss` | Total Social Security for everyone on the return | 0 or more, default 0. One combined figure: how much is taxable depends on all your income together. |
| `cs` | Proceeds of a sale that produces a capital gain | 0 or more, default 0 |
| `cb` | Cost basis, as a percent of the proceeds | 0 to 100, default 60. The long-term gain is `cs` times (100 minus `cb`) divided by 100. |
| `qd` | Qualified dividends | 0 or more. Taxed with the capital gain. |

### Income details (ordinary income and deductions)

These are the entries in the **Income details** section of the page. A link that names any of them
opens that section, even when the value is 0. The section is otherwise folded.

| Name | Meaning | Negative allowed? |
|---|---|---|
| `wg` | Wages, 1099 or business income | Yes. A loss offsets your other income, and taxable income does not go below zero. |
| `it` | Interest | No |
| `nd` | Non-qualified dividends | No |
| `sg` | Short-term capital gains | Yes. A loss is netted against the long-term gain first. A net capital loss offsets only $3,000 of income a year, and the rest is ignored as a carryforward. |
| `rd` | Required minimum distribution. Taxed as ordinary income, and counted as retirement income in the states that exempt it. It cannot be converted to a Roth | No |
| `ri` | Other IRA, 401k or pension withdrawals (a pension is here because the states that exempt retirement income treat it like IRA money) | No |
| `rc` | Roth conversion. Taxed as ordinary income, and counted as retirement income in the states that exempt it | No |
| `rt` | IRA withdrawal taken to pay the year's income tax. Taxed as ordinary income, and counted as retirement income in the states that exempt it. `withdrawalForTax` works out the amount | No |
| `ra` | Set to `1` to pay the tax from the IRA automatically: `rt` is then ignored and the withdrawal is always `withdrawalForTax` for the other entries. `bracketRoom` and `irmaaRoom` then count that withdrawal, so a conversion of the room stays on the line | Off unless set |
| `rw` | Set to `1` to treat income swept above what you entered as IRA or 401k money | Only matters in states that exempt retirement income |
| `ot` | Other ordinary income | Yes |
| `sr` | The taxable part of last year's state or local income tax refund (Schedule 1, line 1): 0 if you took the standard deduction last year, usually all of it if you itemized | No. Federal ordinary income only: it is in AGI, MAGI and Social Security taxability, never in state income, investment income or retirement income. |
| `mu` | Municipal bond interest (tax-exempt interest), entered separately from `it` | No. Not in income tax, but counted in MAGI (IRMAA), in how much Social Security is taxable and in the SALT phase-out. |
| `ui` | US Treasury interest, a part of `it` that is exempt from state tax | No. Limited to `it`. |
| `sm` | Municipal interest your state taxes, a part of `mu` | No. Limited to `mu`. Added to state income only. |
| `un` | Untaxed income, such as a Roth withdrawal or cash | No. Counts in Gross income and Net income only. |
| `pt` | Property and local taxes, for the SALT deduction | No. Enter real estate and local taxes only: state income tax is computed for you. |

`wg`, `it`, `nd`, `sg`, `ri`, `rc`, `rt`, `ot` and `sr` add up to the **ordinary income entered**. The chart marks it
with a teal line, the Ordinary slider shows it, and it is the income a `return` link calculates at.

### Medicare

| Name | Meaning | Values and default |
|---|---|---|
| `pm` | Your MAGI from two years before `yr` | 0 or more, optional. Medicare charges this year's IRMAA from that figure. Enter it and this year's taxes include the charge. Leave it out and they include none. |

### What the chart shows

| Name | Meaning | Values and default |
|---|---|---|
| `pi` | Ordinary income to show on the chart, which fills the details panel and is the income a `return` link calculates at. The page sets Other ordinary income (`ot`) so the entries add up to it. | Any number, negative allowed (a net loss). Default: the ordinary income entered. |
| `vl`, `vh` | The visible range, as **total** income (the top axis) | Low and high, in dollars, from -300000 up. Default 30000 to 620000. Omit both for the default view. |
| `ex` | Set to `1` to switch on Explain, which labels what moves the tax rate | Off by default |
| `show` | Which lines the Tax Rates chart draws, as a comma list: `fedeff` Federal Effective, `steff` State Effective, `toteff` Total Effective, `fedmarg` Fed Marginal, `stmarg` State Marginal, `cg` Fed CG Rate, `allin` Total incl. IRMAA | Every line. `show=toteff,fedmarg` draws only those two. Order, capitals and spaces do not matter. A name that is not on the list is reported as a link error. Clicking an entry in the chart legend hides or shows that line, and **Share** writes the lines on screen as `show`. A saved plan does not keep it. |

### Asking for a result

| Name | Meaning |
|---|---|
| `return` (or `result`) | Show the result as a line of comma-separated numbers, and copy it to the clipboard. See [Getting a result](#getting-a-result-with-return). |

### Old parameters

Links made by earlier versions still work. `zl`, `zh` and `zs` (the old ordinary-income view range) are
converted to `vl` and `vh`. `me`, `ob`, `sh` and `az` (AutoZoom, which no longer exists) do nothing and are ignored.

## State codes

`AL` Alabama, `AK` Alaska, `AZ` Arizona, `CA` California, `CO` Colorado, `CT` Connecticut,
`DC` District of Columbia, `FL` Florida, `GA` Georgia, `ID` Idaho, `IL` Illinois, `IN` Indiana,
`IA` Iowa, `KY` Kentucky, `ME` Maine, `MD` Maryland, `MA` Massachusetts, `MI` Michigan,
`MN` Minnesota, `MS` Mississippi, `MT` Montana, `NE` Nebraska, `NV` Nevada, `NH` New Hampshire,
`NY` New York, `NC` North Carolina, `ND` North Dakota, `OH` Ohio, `OR` Oregon, `PA` Pennsylvania,
`SC` South Carolina, `SD` South Dakota, `TN` Tennessee, `TX` Texas, `VA` Virginia, `WA` Washington,
`WI` Wisconsin, `WY` Wyoming.

The page's State list is the authority. It grows whenever a state is added to the shared tax tables,
and this list can lag behind it.

## Examples

A single filer in Texas with $60,000 of wages and $24,000 of Social Security:

```
?st=SGL&s=TX&yr=2026&wg=60000&ss=24000
```

A couple in California with a $200,000 gain, a $30,000 IRA withdrawal and a $9,000 property tax bill,
looking at 2028 with their MAGI from 2026 entered:

```
?st=MFJ&s=CA&yr=2028&cs=200000&cb=0&ri=30000&pt=9000&pm=150000
```

A business loss, with the view starting at a Fed income of $0:

```
?st=SGL&s=CA&wg=-40000&ss=24000&cs=60000&cb=0&vl=0&vh=300000
```

## Building links in a spreadsheet

Build the address with `&` to join text and cells, and put it in `HYPERLINK`. This works the same in
Excel and in Google Sheets. With the filing status in B2, the state in B3, the year in B4, Social
Security in B5, wages in B6 and interest in B7:

```
=HYPERLINK("https://tools.netcitizen.us/standalone/IncomeTaxPlanner.html?st="&B2&"&s="&B3&"&yr="&B4&"&ss="&B5&"&wg="&B6&"&it="&B7, "Open in planner")
```

Tips:

- **Skip zeros.** A parameter you leave out takes its default, so a short link is easier to read and
  stays under the length limit. Join each optional piece with `IF`, for example
  `IF(B6=0,"","&wg="&B6)`.
- **Plain numbers.** Send the cell's value, not its formatted text. If a cell shows `$60,000`, the
  link needs `60000`, so refer to the cell directly and do not use `TEXT()` on it.
- **Length.** Excel can limit the address inside `HYPERLINK` to 255 characters in some versions, and
  browsers have limits of their own. If a link stops working, drop the zero amounts.
- **Text values.** The state and filing status are letters only, so they need no encoding.

## Getting a result with `return`

Add `return` (or `result`, which means the same) and the page calculates at one ordinary income and
shows the answer in a box at the top of the page, with the field names above the values so that an
added field cannot hide in an unlabeled list. **Copy** puts the values on the clipboard in the order shown,
and **Copy with Names** puts the names above them. It also copies the answer to
the clipboard by itself, as if you had pressed Copy. Many browsers refuse a copy that no click asked
for, and the box then says "Not copied: press Copy", so do not rely on the clipboard being filled.

```
?st=SGL&s=CA&a1=65&yr=2026&wg=60000&it=2000&ri=30000&ss=24000&return
```

```
ordinary,fedIncome,grossIncome,agi,magi,fedTax,stateTax,irmaa,irmaaFuture,totalTax,effRate,fedMarginal,stateMarginal
92000,116000,116000,112400,112400,14620.68,4554.29,0,0,19174.97,0.165301,0.2332,0.093
```

The same result is on the page without a link: under the details panel at the bottom of the chart, the
**Result for a spreadsheet** row has two buttons that copy it for the ordinary income on the chart. **Copy** puts the
default fields on the clipboard with their names on a first line. **Copy all fields** gives the inputs the result was calculated from, then every calculated field. Both carry names because the set of fields may change over time, and a
bare line of numbers would not say which is which.

**Which income it calculates at.** The ordinary income entered under Income details (`wg` + `it` +
`nd` + `sg` + `ri` + `ot`). In the example that is 60000 + 2000 + 30000 = 92000. Add `pi` to calculate
at a different ordinary income: the page changes Other ordinary income (`ot`) by whatever it takes
for the entries to add up to `pi`, so the inputs listed by `return=all` show that `ot`.

**Which fields.** `return` by itself (or `return=1`) gives the default set shown above. `return=all`
gives every input, then every calculated field, each family after a blank column named `inputs` or
`calculated` (use those two names in a list of your own to mark the same split). A comma list picks
exactly the ones you want, in the order you give, and can mix results with inputs:

```
?st=SGL&s=CA&wg=60000&return=fedTax,stateTax,totalTax
```

A name the page does not know produces `ERROR: unknown field` and the name, so a typo cannot pass for
a result.

**In a spreadsheet, list the fields you want** (`return=fedTax,stateTax,totalTax`) and do not rely on the
default set. The default set may gain fields, and a spreadsheet that reads the values by position would
then shift by a column. A list you wrote stays as you wrote it.

Dollar amounts are for the whole year, in the dollars of `yr`, rounded to cents. Rates are fractions
(`0.2332` is 23.32%), rounded to six places.

| Field | Meaning |
|---|---|
| `ordinary` | The ordinary income calculated at |
| `fedIncome` | Ordinary income plus all Social Security plus capital gains and qualified dividends. The page calls it Fed income. |
| `grossIncome` | `fedIncome` plus tax-exempt (municipal bond) interest: everything that came in |
| `agi` | Adjusted gross income |
| `magi` | Modified AGI, which sets IRMAA |
| `taxableSS` | The part of Social Security that is taxable |
| `deduction` | The federal deduction used, including any senior deduction |
| `seniorDeduction` | The OBBBA senior deduction inside it |
| `stateDeduction` | The state deduction used |
| `itemized` | 1 if itemizing beat the standard deduction, otherwise 0 |
| `fedOrdinaryTax` | Federal tax on ordinary income |
| `fedCgTax` | Federal tax on capital gains and qualified dividends |
| `niit` | The 3.8% net investment income tax |
| `fedTax` | Federal total: ordinary, capital gains and NIIT |
| `stateTax` | State income tax |
| `incomeTax` | Federal plus state |
| `irmaa` | The IRMAA you owe this year, from `pm` (0 when `pm` is not given) |
| `irmaaTier` | Its tier, 0 to 5 |
| `totalTax` | Federal, state and this year's IRMAA |
| `netIncome` | `grossIncome` minus `totalTax` |
| `effRate` | Income taxes divided by `fedIncome`. It leaves IRMAA out. |
| `allInRate` | `totalTax` divided by `fedIncome`, IRMAA included |
| `fedMarginal` | Federal marginal rate on ordinary income, measured over a $1,000 step |
| `stateMarginal` | State marginal rate |
| `cgRate` | Federal capital-gains rate, including NIIT when it applies |
| `irmaaFuture` | The IRMAA this income will cause two years from `yr` |
| `irmaaFutureTier` | Its tier, 0 to 5 |
| `bracketRoom` | Roth conversion room: how much more ordinary income fits before the federal bracket rises. Blank in the top bracket. |
| `irmaaRoom` | Roth conversion room: how much more fits before MAGI reaches the next IRMAA tier (the tier it sets two years from `yr`). Sitting right under a tier line, it gives the room to the tier after. Blank in the top tier. |
| `conversionTax` | The federal and state income tax the Roth conversion `rc` itself adds, before any IRA withdrawal that pays it (0 when `rc` is not given) |
| `withdrawalForTax` | The IRA withdrawal that pays the year's federal and state income tax, tax on the withdrawal itself included: the tax now, plus the tax that withdrawing it adds, plus the tax on that. Worked out from the income without `rt`, so it does not change when `rt` is set. Put it in `rt` to see the result. |
| `iraTotal` | Everything taken from IRAs and 401ks: `rd` + `ri` + `rc` + `rt`. The most that can be converted is this less `rd`, which must be taken first |

**Marker fields.** `inputs` and `calculated` hold no value. Each is a blank column carrying its name, so a
line that mixes the two families shows where one ends and the other starts.

**Input fields.** `return=all`, and any comma list, can also name the inputs, spelled as in the link:
`st`, `s`, `a1`, `a2`, `yr`, `in`, `ss`, `cs`, `cb`, `pm`, `wg`, `it`, `nd`, `sg`, `ri`, `rc`, `rt`, `ot`, `qd`, `mu`,
`ui`, `sm`, `pt`, `rw` and `ra` (and `rd`, which comes with the other withdrawals). `st` and `s` come back as text (`SGL`, `TX`). `a2` is blank for a single filer and `pm` is
blank when it was not entered. A result can then say what it was a result of.

### What a spreadsheet can do with it

You open the link, copy the line, paste it into a cell, and split it into columns (**Data, Text to
Columns** in Excel; **Data, Split text to columns** in Google Sheets). That works today.

What does not work against this site is a formula that fetches the answer by itself, such as Excel's
`WEBSERVICE()` or Google Sheets' `IMPORTDATA()`. Those functions read whatever text a web server
sends back. This site is a set of plain pages with no server behind them, and the planner calculates
in your browser after the page loads, which `WEBSERVICE()` does not do: it would receive the page's
source code and not the result.

LibreOffice Calc can have the answer in cells by itself, with your figures never leaving your
computer, by using the small program described next.

For scripts that drive a real browser, the page exposes `window.taxResult()`, which returns
`{ fields, values, csv }` for the current inputs.

## Calculating in LibreOffice Calc, or from a script

`taxcalc.js` is the planner's calculation as a program for [node](https://nodejs.org/), with no other
installation. It takes the same parameter names as the link and writes the same line as `return`, so
a link and a command give the same figures. Keep `taxcalc.js`, `taxcalc_core.js`, `taxengine.js` and
`medicare_costs.js` together in one folder.

```
node taxcalc.js "st=SGL&s=CA&yr=2026&wg=60000&ss=24000&return=fedTax,stateTax,totalTax"
```

Besides the link parameters it understands four more:

| Name | Meaning |
|---|---|
| `return` | The fields to write, as above: a comma list, `all`, or nothing for the default set |
| `vary` | `key:value1,value2,...` repeats the request once per value of one key and writes one line each, for example `vary=wg:40000,60000,80000` |
| `header` | `1` puts the field names on the first line |
| `v` | The format of the line. This is `1`; any other number is refused. Fields are only ever added at the end of the default line and never renamed, so a sheet reading it by position keeps working |

Dollar amounts and rates are as in the table above. An error is a single line beginning `ERROR:`, and
on the command line it also exits with status 1.

**A server a cell can call.** `node taxcalc.js --serve` listens on `127.0.0.1` only (port 8765, or the
number you give) and answers the same parameters. In Calc, with the year in B2, wages in B3 and
Social Security in B4:

```
=VALUE(WEBSERVICE("http://127.0.0.1:8765/?st=SGL&s=CA&yr="&B2&"&wg="&B3&"&ss="&B4&"&return=totalTax"))
```

Asking for one field gives a bare number. Asking for several gives one comma-separated line, which
`TEXTSPLIT(cell, ",")` spreads across columns. A `vary` request gives one line per value, so
`TEXTSPLIT(cell, ",", CHAR(10))` fills a block from a single call, which is much cheaper than a
call per cell. In a locale whose decimal mark is a comma, use `NUMBERVALUE(text, ".")` in place of
`VALUE()`.

The server answers an error with the `ERROR:` line and a normal status, because Calc shows `#VALUE!`
for any other status and hides the reason. Calc asks you to approve a document that fetches from an
address the first time you reopen it; **Tools, Options, LibreOffice Calc, General, Update links when
opening** controls that.

**A forecast, one row per year.** Put a header row of parameter names (`yr`, `st`, `s`, `wg`, `ss`,
`pm`, and so on) and one scenario per row, then save the sheet as CSV. A column that is not a
parameter name, such as a label, is ignored, and a blank cell means the parameter was not given.

```
node taxcalc.js --csv forecast.csv --out tax.csv return=fedTax,stateTax,irmaa,totalTax
```

writes `tax.csv` with the field names and one result row for each scenario row, in the same order.
Open it in Calc, or pull it into the forecast with **Sheet, Link to External Data**. Without `--out`
the rows are printed. An error names the row it was on.

The server never writes a file and keeps nothing; the program does not send anything anywhere.

## Before you share a link

The README explains the risk in full: [Privacy Considerations](https://tools.netcitizen.us/#privacy-considerations). In short, a link with parameters is personal financial information.

The calculation runs in your browser. A link carries your figures in plain text, so they are in your
browser history and in anything you paste the link into, including the spreadsheet and any email or
chat.

The page tells Google Analytics only its own address and the state, not the rest of the query, and it
sends other sites only the site's address as the referrer. The Cloudflare page counter reads the full
address and cannot be given a shorter one, so the page does not load it when the address carries
anything besides the state. If you do not want amounts in an address at all, type them into the page
instead.
