<p align="center">
  <img src="assets/logo.png" alt="FvalNum logo" width="440">
</p>

# fvalnum-ts

Official **TypeScript** SDK for **FvalNum**: phone number validation and formatting for 26 African countries, with automatic country, operator and line-type detection.

> **Status:** v1.0.0 in preparation. The API is not published yet.

## How it works

fvalnum-ts is a thin layer. All validation rules, numbering tables and detection logic live in **FvalNum Core** ([fomadev/fvalnum](https://github.com/fomadev/fvalnum)); this SDK loads the compiled engine (WebAssembly), with complete types, and exposes the same result everywhere:

```json
{ "valid": true, "country": { "iso2": "CD", "dialCode": "243" }, "operator": { "name": "Vodacom" }, "lineType": "mobile", "error": null }
```

## License

- This SDK: [MIT](LICENSE).
- The engine it loads, FvalNum Core: Fordima Public License (FPL). See [NOTICE](NOTICE).
