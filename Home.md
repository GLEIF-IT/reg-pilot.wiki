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

| ENV Variable                  | Defaults                                      | Versions                       | Description
|-------------------------------|-----------------------------------------------|--------------------------------|---------------------------|
| VERIFIER_AUTHORIZATIONS       | http://vlei-verifier:7676/authorizations/     | 0.0.1-legacy, 0.0.2, 0.0.3     | To check whether an AID has a valid and authorized vLEI ECR credential.
| VERIFIER_PRESENTATIONS        | http://vlei-verifier:7676/presentations/      | 0.0.1-legacy, 0.0.2, 0.0.3     | API endpoint for clients to present credentials to perform cryptographic verification.
| VERIFIER_REPORTS              | http://vlei-verifier:7676/reports/            | 0.0.1-legacy                   | API endpoint to access verification reports 
| VERIFIER_REQUESTS             | http://vlei-verifier:7676/request/verify/     | 0.0.1-legacy, 0.0.2, 0.0.3     | API endpoint for initiating verification requests against submitted credentials.
| VERIFIER_ADD_ROT              | http://vlei-verifier:7676/root_of_trust/      | 0.0.1-legacy, 0.0.2, 0.0.3     | API endpoint for addingroot of trust to the verifier.
| FILER_REPORTS                 | http://reg-pilot-filer:7878/reports/          | 0.0.2, 0.0.3, 0.1.0            | API endpoint to retrieve reports from the filer service.
| FILER_ADMIN_UPLOAD_STATUSES   | http://vlei-verifier:7676/root_of_trust/      | 0.0.2, 0.0.3, 0.1.0            |
| VLEI_VERIFIER                 | http://vlei-verifier:7676/                    | 0.1.0                          | Base URL for the vLEI Verifier service.

### vlei-verifier setup: 

| ENV Variable                  | Defaults                                      | Versions                       | Description
|-------------------------------|-----------------------------------------------|--------------------------------|---------------------------|
| VERIFIER_CONFIG_FILE          | verifier-config-public.json                   | 0.0.3, 0.0.4, 0.1.0            | Specifies the configuration file for the verifier. Users can set this to an available config file or provide a custom configuration.
| VERIFIER_ENV                  | production                                    | 0.0.3, 0.0.4, 0.1.0            | Defines the environment mode (dev or production). In production mode, the /root_of_trust endpoint is disabled for security.
| VERIFY_ROOT_OF_TRUST          | True                                          | 0.0.3, 0.0.4, 0.1.0            | Enables or disables root of trust validation
| KERI_BASER_MAP_SIZE           | 104857600 (100 MB)                            | 0.0.3, 0.0.4, 0.1.0            | Sets the maximum size for the LMDB database used by the verifier.
| FILER_CHUNK_SIZE              | 4194304                                       | 0.0.3, 0.0.4, 0.1.0            | Configures the chunk size for file processing, optimizing memory usage for handling large files.
  
### reg-pilot-filer setup:

| ENV Variable                  | Defaults                                      | Versions                       | Description
|-------------------------------|-----------------------------------------------|--------------------------------|---------------------------|
| VLEI_VERIFIER                 | http://vlei-verifier:7676                     | 0.0.1, 0.0.2, 0.1.0            | Base URL for the vLEI Verifier service.
| KERI_BASER_MAP_SIZE           | 104857600                                     | 0.0.1, 0.0.2, 0.1.0            | Sets the maximum size for the LMDB database used by the verifier.
| FILER_CHUNK_SIZE              | 4194304                                       | 0.0.1, 0.0.2, 0.1.0            | Configures the chunk size for file processing, optimizing memory usage for handling large files.

## Deployment Logs
For the deployment history of the remote services, see the [DEPLOYMENTS.md](https://github.com/GLEIF-IT/reg-pilot/blob/main/DEPLOYMENTS.md) file.

