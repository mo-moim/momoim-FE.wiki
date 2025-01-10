로컬에서 `Set-Cookie` 테스트를 위해 HTTPS 설정이 추가되었습니다.  
아래 순서대로 설정을 진행해주세요! (MacOS 기준)

### **1. /etc/hosts 파일 수정**  

```bash
sudo vim /etc/hosts
```

다음 줄을 추가합니다:  
```plaintext
127.0.0.1 local.momoim.co.kr
```

저장 후 나가기 (`ESC` + `:wq`)

### **2. mkcert 설치 및 설정**

1. **mkcert 설치**  
   ```bash
   brew install mkcert
   ```

2. **mkcert 초기화 (로컬 인증기관 설치)**  
   ```bash
   mkcert -install
   ```

3. **local.momoim.co.kr 도메인용 인증서 생성**  
   ```bash
   mkcert local.momoim.co.kr
   ```

### **3. DNS 캐시 초기화**  

다음 명령어를 실행해 DNS 캐시를 초기화합니다:  
```bash
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

### **4. HTTPS 서버 실행**  

위 과정을 완료한 후, 다음 명령어를 실행하여 HTTPS 서버를 시작합니다:  
```bash
npm run dev:https
```

- **참고**: `npm run dev:https` 명령어는 `package.json`에 추가되어 있습니다.  
- 테스트는 [https://local.momoim.co.kr:3000/](https://local.momoim.co.kr:3000)에서 진행하세요.