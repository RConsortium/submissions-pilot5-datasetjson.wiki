# Comparison of Dataset-JSON v1.0 vs v1.1

| Aspect | v1.0 | v1.1 |
|--------|------|------|
| **Release Date** | 23 August 2023 | 5 December 2024[^1] |
| **Standard Context** | Part of ODM v2.0 | Independent standard[^2] |
| **Structure** | Nested JSON | Flattened structure[^3] |
| **Datatype Support** | Basic types | Expanded types[^4] |
| **Target Data Type Conversion** | Not defined | Introduced `targetDataType`[^4] |
| **Missing Value Representation** | Ambiguous | `null` and `""`[^5] |
| **NDJSON Support** | Not supported | Supported[^4] |
| **Compression Format** | None | DSJC format[^6] |
| **OID Requirements** | Mostly required | Optional[^4] |
| **ITEMGROUPDATASEQ** | Present | Removed[^5] |
| **isReferenceData Attribute** | Included | Removed[^5] |
| **Define-XML Linkage** | Supported | Enhanced[^2] |
| **Tooling & Viewer Support** | Limited | Updated tools[^4] |
| **User Guide** | Minimal | Comprehensive[^4] |
| **API Specification** | Not available | Draft introduced[^6] |
| **Public Review Feedback** | Not applicable | 58 issues reviewed[^5] |

## References

[^1]: CDISC (2023). *Dataset-JSON v1.0*. Available at: https://www.cdisc.org/standards/data-exchange/dataset-json/dataset-json-v1-0 [Accessed 15 Sep. 2025].

[^2]: CDISC (2024). *Dataset-JSON v1.1*. Available at: https://www.cdisc.org/standards/data-exchange/dataset-json/dataset-json-v1-1 [Accessed 15 Sep. 2025].

[^3]: CDISC (2024). *Dataset-JSON v1.1 Public Review Presentation*. Dataset-JSON-v1-1-Public-Review.pptx [Accessed 15 Sep. 2025].

[^4]: CDISC (2024). *Dataset-JSON v1.1 GGG Final Presentation*. Dataset-JSON-v1-1-GGG-Final.pptx [Accessed 15 Sep. 2025].

[^5]: CDISC (2024). *Public Review Metrics and Issue Dispositions*. Dataset-JSON-v1-1-GGG-Final.pptx [Accessed 15 Sep. 2025].

[^6]: CDISC (2025). *Dataset-JSON v1.1 API v1.0 Standard and Compressed Dataset-JSON v1.1*. Available at: https://www.cdisc.org/public-review/dataset-json-v1-1-api-v1-0-standard-and-compressed-dataset-json-v1-1 [Accessed 15 Sep. 2025].