# APIs do INMET

## Os possíveis estados de clima
https://github.com/chubin/wttr.in/blob/master/lib/constants.py

## Previsão para sua cidade do dia e próximos dias
curl 'https://apiprevmet3.inmet.gov.br/previsao/4119905' \
  -H 'User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:140.0) Gecko/20100101 Firefox/140.0' \
  -H 'Accept: application/json, text/javascript, */*; q=0.01' \
  -H 'Accept-Language: en-US,en;q=0.5' \
  -H 'Accept-Encoding: gzip, deflate, br, zstd' \
  -H 'Origin: https://portal.inmet.gov.br' \
  -H 'Connection: keep-alive' \
  -H 'Referer: https://portal.inmet.gov.br/' \
  -H 'Sec-Fetch-Dest: empty' \
  -H 'Sec-Fetch-Mode: cors' \
  -H 'Sec-Fetch-Site: same-site' \
  -H 'Pragma: no-cache' \
  -H 'Cache-Control: no-cache'

## Gráfico Condições Diárias
curl 'https://apitempo.inmet.gov.br/estacao/front' \
  -X POST \
  -H 'User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:140.0) Gecko/20100101 Firefox/140.0' \
  -H 'Accept: */*' \
  -H 'Accept-Language: en-US,en;q=0.5' \
  -H 'Accept-Encoding: gzip, deflate, br, zstd' \
  -H 'Content-Type: application/x-www-form-urlencoded; charset=UTF-8' \
  -H 'Origin: https://portal.inmet.gov.br' \
  -H 'Connection: keep-alive' \
  -H 'Referer: https://portal.inmet.gov.br/' \
  -H 'Sec-Fetch-Dest: empty' \
  -H 'Sec-Fetch-Mode: cors' \
  -H 'Sec-Fetch-Site: same-site' \
  -H 'Pragma: no-cache' \
  -H 'Cache-Control: no-cache' \
  --data-raw 'data_inicio=2025-10-05^&data_fim=2025-10-05^&estacao=A818^&seed=a4cd36b4bc38cecfb65450a2f3d9c1aae950ae60%26NjJiYzViYzQzNGVlODdhZGUwODljZTE3NjIxNjk4ZjkzM2VhYTQ1ZAYTRjZDM2YjRiYzM4Y2VjZmI2NTQ1MGEyZjNkOWMxYWFlOTUwYWU2MA%3D%3D^&gcap=0cAFcWeA6sdwyeQS3bdsN7eU-mDN5K8al3k8yD1dCWjcTswIFT10xGrsCH5ygQvB8XMsITZS0VVEU_3icOTh4Xffjtd-E9FVECiNYJPahlSgyL-diwsPumSH3YrhRX0iixjb08JSh16HTvT7bgCWa4IQuAlnEeZoefg10mcxzjRohf_Rkpw6l7P0n24Cny7EwxnUZFT73PrZF9HmNHpXwOXUFQ1dxb8dNXBHM5b4EvgWLHdsyDidiEW_-NTN6_j7lIBBW5mexwnaRA3kkDb4AfyVaX-1-kYNIaY7t1enaFbH9YRapQlGiIsmTpPYrJWL6r23rxAEhpqF76Rnws1UgWdda0e7n6pbq1D1nzf4KEhDSzafjSWXrE067I4GSMVBTU697DOvdbSrEk3oi17pK6QsbrgCDvDdxCksgShhGEiFaNNp5vQugqGeS89qsYsLEjOlM20saqeN44fxmd189v5-JdSxvDyL4v1KrSj4svB2rfkgI5rpWc3boEtlsFALDYaYPtn_2gXvWq_9yEbk4BoWvNxQcnzbEEXXlTi3Ci1hnF26_QeZw877diBkRD4j9eiB0aYabzljdfqNFkGyrowm8tiEVrhQ1_S4yu42QE1pp8d-twrN-uVAf8jdM2yJATwyjhVjsdXfuFNLf9_2rXEqOSO9uX7L6fujmpnSMDOpnTSdaO5dMvKhTEiCrJs-Y5Hb_pthVmftydmw5aVfa-gBqHJAp-oNWsJM4rGn3wlRh1BRgjbeszG1mnaZ5xF2TEnMs6_h1nF4rcC0npiYAeZ9IWjt9tSWobng'

## Informações de alertas
curl 'https://apiprevmet3.inmet.gov.br/avisos/ativos' \
  -H 'User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:140.0) Gecko/20100101 Firefox/140.0' \
  -H 'Accept: application/json, text/plain, */*' \
  -H 'Accept-Language: en-US,en;q=0.5' \
  -H 'Accept-Encoding: gzip, deflate, br, zstd' \
  -H 'Origin: https://alertas2.inmet.gov.br' \
  -H 'Connection: keep-alive' \
  -H 'Referer: https://alertas2.inmet.gov.br/' \
  -H 'Sec-Fetch-Dest: empty' \
  -H 'Sec-Fetch-Mode: cors' \
  -H 'Sec-Fetch-Site: same-site' \
  -H 'Pragma: no-cache' \
  -H 'Cache-Control: no-cache'

## Informações da estação
curl 'https://apiprevmet3.inmet.gov.br/estacao/proxima/4119905' \
  -H 'User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:140.0) Gecko/20100101 Firefox/140.0' \
  -H 'Accept: application/json, text/javascript, */*; q=0.01' \
  -H 'Accept-Language: en-US,en;q=0.5' \
  -H 'Accept-Encoding: gzip, deflate, br, zstd' \
  -H 'Origin: https://portal.inmet.gov.br' \
  -H 'Connection: keep-alive' \
  -H 'Referer: https://portal.inmet.gov.br/' \
  -H 'Sec-Fetch-Dest: empty' \
  -H 'Sec-Fetch-Mode: cors' \
  -H 'Sec-Fetch-Site: same-site' \
  -H 'Pragma: no-cache' \
  -H 'Cache-Control: no-cache'
