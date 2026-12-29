# DrumLedger

Rebuild fuel stock by tank and separate unexplained stock changes from gaps between shift handovers.

**टंकी में बचे तेल का अंतर देखें।**

[Download ZIP](https://github.com/rahulsharma7700/DrumLedger/archive/refs/heads/main.zip) · [Example input](example.csv) · [MIT license](LICENSE)

## Run offline

1. Extract the ZIP and open **index.html** in a recent browser. The built-in example runs immediately.
2. Keep the column names and order. Paste a table from a spreadsheet or open a UTF-8 CSV or TSV file.
3. Select **Analyze rows**. Review the highlighted results and export CSV or JSON.

हिन्दी में उपयोग करने के लिए ZIP निकालें और index.html खोलें। उदाहरण के अनुसार अपना डेटा डालें। Analyze rows दबाएँ और रिपोर्ट डाउनलोड करें।

## Input and assumptions

Rows must follow shift order for each tank. Use litres, including a per-row tolerance. Actual minus expected is negative for shortage. A gap compares opening stock with the last measured close. Check physical readings before adjustments.

```csv
tank,shift,open,received,issued,measured,tolerance
East,D1,500,50,100,450,2
East,N1,440,0,70,365,2
West,D1,30,0,45,0,1
```

The example produces 3 results, with 2 marked for review. Expected statuses in order are **OK**, **handover gap + short**, **overdrawn**.

## Limits and privacy

- Runs locally without packages, analytics, remote APIs or sign-up. Reloading resets the example. Use synthetic identifiers for sensitive data.
- Up to 5,000 records and 1 MB per file. No blank fields. Leading and trailing whitespace is trimmed. Use decimal points without thousands separators. The preview shows up to 300 results. Exports include all results.
- CSV export prefixes text beginning with common spreadsheet formula characters with an apostrophe. Use JSON for exact string values. Review externally supplied files before opening them in spreadsheet software.
- Results depend on the supplied records and rules above. Investigate flags before taking action. This tool never modifies your source file.

## Test or contribute

Run `node --test test.mjs` with Node.js 22 or newer. Tests exercise the engine inside index.html and simulate the page controls with a minimal DOM. For changes, add a synthetic edge case and explain the expected result. Keep private business data out of issues and pull requests.

MIT licensed for personal and commercial use. Keep the copyright and license notice when redistributing.
