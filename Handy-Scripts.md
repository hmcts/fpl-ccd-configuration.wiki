## Obtaining Service Auth Token
```bash
#!/usr/bin/env bash
set -eu
​
secret=${1:-36ZBBTC7E3YWORUO}
microservice=${2:-"fpl_case_service"}
s2s_host=${3:-"http://rpe-service-auth-provider-aat.service.core-compute-aat.internal"}
​
otp=$(oathtool -b --totp $secret)
​
export http_proxy=proxyout.reform.hmcts.net:8080
curl --insecure --fail --show-error -X POST "${s2s_host}/lease" -H "Content-Type: application/json" -d '{"microservice": "'${microservice}'","oneTimePassword": "'${otp}'"}'
```