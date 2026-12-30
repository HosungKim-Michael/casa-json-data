# casa-json-data

CASA 배분 웹앱이 쓰는 데이터 파일의 **암호화본**입니다(gzip 압축 후 AES-256-GCM, 앞 12바이트가 IV).
해독 열쇠는 이 저장소에 없으며, 웹앱 서버의 비밀값으로만 보관합니다. `manifest.json`에 각 파일의 SHA-256이 있습니다.
