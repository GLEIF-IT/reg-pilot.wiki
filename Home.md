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

Legacy combinations(with no Filer):

| Verifier  |       API      |  Filer  |
|-----------|----------------|---------|
|   0.0.3   |  0.0.1-legacy  |    -    |
|   0.0.4   |  0.0.1-legacy  |    -    |

## Environment setup:
### reg-pilot-api setup:  

| ENV Variable                  | Defaults                                      | Versions                       |
|-------------------------------|-----------------------------------------------|--------------------------------|
| VERIFIER_AUTHORIZATIONS       | http://vlei-verifier:7676/authorizations/     | 0.0.1-legacy, 0.0.2, 0.0.3     |
| VERIFIER_PRESENTATIONS        | http://vlei-verifier:7676/presentations/      | 0.0.1-legacy, 0.0.2, 0.0.3     |
| VERIFIER_REPORTS              | http://vlei-verifier:7676/reports/            | 0.0.1-legacy                   |
| VERIFIER_REQUESTS             | http://vlei-verifier:7676/request/verify/     | 0.0.1-legacy, 0.0.2, 0.0.3     |
| VERIFIER_ADD_ROT              | http://vlei-verifier:7676/root_of_trust/      | 0.0.1-legacy, 0.0.2, 0.0.3     |
| FILER_REPORTS                 | http://reg-pilot-filer:7878/reports/          | 0.0.2, 0.0.3, 0.1.0            |
| FILER_ADMIN_UPLOAD_STATUSES   | http://vlei-verifier:7676/root_of_trust/      | 0.0.2, 0.0.3, 0.1.0            |
| VLEI_VERIFIER                 | http://vlei-verifier:7676/                    | 0.1.0                          |

### vlei-verifier setup: 

| ENV Variable                  | Defaults                                      | Versions                       |
|-------------------------------|-----------------------------------------------|--------------------------------|
| VERIFIER_CONFIG_FILE          | verifier-config-test.json                     | 0.0.3, 0.0.4, 0.1.0            |
| VERIFIER_ENV                  | production                                    | 0.0.3, 0.0.4, 0.1.0            |
| VERIFY_ROOT_OF_TRUST          | True                                          | 0.0.3, 0.0.4, 0.1.0            |
| KERI_BASER_MAP_SIZE           | 104857600                                     | 0.0.3, 0.0.4, 0.1.0            |
| FILER_CHUNK_SIZE              | 4194304                                       | 0.0.3, 0.0.4, 0.1.0            |
  
### reg-pilot-filer setup:

| ENV Variable                  | Defaults                                      | Versions                       |
|-------------------------------|-----------------------------------------------|--------------------------------|
| VLEI_VERIFIER                 | http://vlei-verifier:7676                     | 0.0.1, 0.0.2, 0.1.0            |
| KERI_BASER_MAP_SIZE           | 104857600                                     | 0.0.1, 0.0.2, 0.1.0            |
| FILER_CHUNK_SIZE              | 4194304                                       | 0.0.1, 0.0.2, 0.1.0            |

## Deployment Logs
For the deployment history of the remote services, see the [DEPLOYMENTS.md](https://github.com/GLEIF-IT/reg-pilot/blob/main/DEPLOYMENTS.md) file.

