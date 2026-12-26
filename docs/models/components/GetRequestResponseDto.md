# GetRequestResponseDto


## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `request`                                                                  | [RequestLogResponseDto](../../models/components/RequestLogResponseDto.md)  | :heavy_check_mark:                                                         | Request details                                                            |
| `traces`                                                                   | List\<[TraceResponseDto](../../models/components/TraceResponseDto.md)>     | :heavy_check_mark:                                                         | Associated traces                                                          |
| `redaction`                                                                | [Optional\<RedactionNoteDto>](../../models/components/RedactionNoteDto.md) | :heavy_minus_sign:                                                         | Present when values were hidden or filtered.                               |