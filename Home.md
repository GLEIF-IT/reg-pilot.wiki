Welcome to the reg-pilot wiki!
# Compatibility Matrix


| Service  |    Version   | Compatible Verifier Versions | Compatible API Versions | Compatible Filer Versions |
|----------|--------------|------------------------------|-------------------------|---------------------------|
| Verifier | 0.0.3        | -                            | 0.0.2, 0.0.1-legacy     | 0.0.1, 0.0.2              |
| Verifier | 0.0.4        | -                            | 0.0.2, 0.0.1-legacy     | 0.0.1, 0.0.2              |
| Verifier | 0.1.0        | -                            | 0.1.0                   | 0.1.0                     |
| API      | 0.0.1-legacy | 0.0.3, 0.0.4                 | -                       | -                         |
| API      | 0.0.2        | 0.0.3, 0.0.4                 | -                       | 0.0.1, 0.0.2              |
| API      | 0.0.3        | 0.0.3, 0.0.4                 | -                       | 0.0.1, 0.0.2              |
| API      | 0.1.0        | 0.1.0                        | -                       | 0.1.0                     |
| Filer    | 0.0.1        | 0.0.3, 0.0.4                 | 0.0.2                   | -                         |
| Filer    | 0.0.2        | 0.0.3, 0.0.4                 | 0.0.2                   | -                         |
| Filer    | 0.1.0        | 0.1.0                        | 0.1.0                   | -                         |

reg-pilot-api environment setup:

|           Versions             |  ENV Variable             |                     Default                     |
|--------------------------------|---------------------------|-------------------------------------------------|
|   0.0.1-legacy, 0.0.2, 0.0.3   |  VERIFIER_AUTHORIZATIONS  |    http://vlei-verifier:7676/authorizations/    |
|   0.0.1-legacy, 0.0.2, 0.0.3   |  VERIFIER_PRESENTATIONS   |    http://vlei-verifier:7676/presentations/     |
|          0.0.1-legacy          |  VERIFIER_REPORTS         |        http://vlei-verifier:7676/reports/       |
|   0.0.1-legacy, 0.0.2, 0.0.3   |  VERIFIER_REQUESTS        |    http://vlei-verifier:7676/request/verify/    |
|   0.0.1-legacy, 0.0.2, 0.0.3   |  VERIFIER_ADD_ROT         |    http://vlei-verifier:7676/root_of_trust/     |
|       0.0.2, 0.0.3, 0.1.0      |     FILER_REPORTS         |       http://reg-pilot-filer:7878/reports/      |
|       0.0.2, 0.0.3, 0.1.0      |FILER_ADMIN_UPLOAD_STATUSES|    http://vlei-verifier:7676/root_of_trust/     |
|             0.1.0              |      VLEI_VERIFIER        |           http://vlei-verifier:7676/            |        




Legacy combinations(with no Filer):

| Verifier  |       API      |  Filer  |
|-----------|----------------|---------|
|   0.0.3   |  0.0.1-legacy  |    -    |
|   0.0.4   |  0.0.1-legacy  |    -    |



