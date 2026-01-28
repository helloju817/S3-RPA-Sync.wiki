# 📌 프로젝트 개요

**S3 ↔ RPA Input/Completed Sync**  
본 프로젝트는 **AWS S3 버킷과 RPA 서버 공유폴더 간 자동 동기화**를 수행하는 스크립트입니다.

- **S3 Input → RPA Input** : 원본 파일 자동 다운로드  
- **RPA Completed → S3 Result** : 전처리 완료 파일 자동 업로드  
- **State 관리** : `state.json` 기반으로 중복 방지 및 실행 지속성 확보  
- **Logging** : 모든 실행 내역은 `sync.log`에 기록  

---

## ▶️ 실행

주기 : 60초마다 S3 ↔ RPA Input/Completed 동기화 수행

- 로그 : sync.log에 다운로드/업로드 결과 저장
- State 관리 : 동기화 상태를 저장하여 중복을 방지하고 실행을 이어갈 수 있게 합니다.
- downloaded : 이미 내려받은 파일 목록
- uploaded : 이미 업로드된 파일 목록
- input_times : 각 Input 파일 업로드 시각
 - baseline_time : Completed 업로드 기준 시간

💡 실행이 중단되더라도, state.json 으로 재시작 시 중복 없이 이어서 동작합니다.

