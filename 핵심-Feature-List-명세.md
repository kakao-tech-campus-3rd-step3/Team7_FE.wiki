# 📌 핵심 Feature List 명세

> ### ⚡️ AC (Acceptance Criteria, 기능 허용 수준)  
> - 기능이 완료되었다고 인정받기 위해 충족해야 하는 조건  
> - 개발자가 다 만들었다고 주장하는 것과 사용자가 보기에 진짜 동작한다를 일치시키는 체크리스트  

---

## 🔐 1) 인증 및 권한
**기능**: 로그인/회원가입, 역할(멘토/멘티) 기반 접근 제어  

**관련 이슈**  
- [#19 인증 및 인가 기능](https://github.com/kakao-tech-campus-3rd-step3/Team7_FE/issues/19)  
- [#20 회원가입 및 프로필 관리 기능](https://github.com/kakao-tech-campus-3rd-step3/Team7_FE/issues/20)  

**AC ✅**
- [ ] 이메일/비밀번호 기반 회원가입 및 로그인 가능  
- [ ] 멘토/멘티 역할에 따라 대시보드 라우팅  
- [ ] 세션 유지 및 로그아웃 동작  

---

## 📊 2) 대시보드

### 👨‍🏫 (1) 멘토 대시보드
**기능**: 멘티 목록 관리, 프로필 확인, 멘티 상태 요약  

**관련 이슈**  
- [#26 멘토 대시보드 구현](https://github.com/kakao-tech-campus-3rd-step3/Team7_FE/issues/26)  

**AC ✅**
- [ ] 멘토가 배정된 멘티들의 리스트를 볼 수 있음  
- [ ] 멘티별 프로필, 희망 기업 등 상세 정보 확인 가능  
- [ ] 멘티 진행률 요약 표시  

---

### 👩‍🎓 (2) 멘티 대시보드
**기능**: 카드 형태로 할 일, 지원 현황 상태 관리  

**관련 이슈**  
- [#24 멘티 지원내역 대시보드 DnD 고도화](https://github.com/kakao-tech-campus-3rd-step3/Team7_FE/issues/24)  
- [#3 멘티 대시보드 구현](https://github.com/kakao-tech-campus-3rd-step3/Team7_FE/issues/3)  

**AC ✅**
- [ ] 카드(지원한 기업에 대한 기업명, 직무, 마감일)를 지원 현황 간에 드래그 앤 드랍 가능  
- [ ] 상태 변경 후 새로고침해도 반영됨  
- [ ] 마감일, 진행 상태 확인 가능  

---

## 📂 3) 문서 관리 및 버전 비교
**기능**: 자기소개서, 이력서, 포트폴리오 업로드 및 버전 관리  

**관련 이슈**  
- [#23 새 버전 문서 만들기 구현](https://github.com/kakao-tech-campus-3rd-step3/Team7_FE/issues/23)  
- [#22 지원기업 포트폴리오 상세보기](https://github.com/kakao-tech-campus-3rd-step3/Team7_FE/issues/22)  
- [#21 지원기업 자기소개서 상세보기](https://github.com/kakao-tech-campus-3rd-step3/Team7_FE/issues/21)  

**AC ✅**
- [ ] 문서 업로드 및 새 버전 생성 가능  
- [ ] 버전 히스토리에서 원하는 버전 선택 가능  
- [ ] 문서/기업별 상세 보기 제공  

---

## ✨ 4) 문서 Diff 기능
**기능**: 문서의 변경 사항 비교(diff)  

**관련 이슈**  
- [#6 자기소개서 버전비교 기능 추가](https://github.com/kakao-tech-campus-3rd-step3/Team7_FE/issues/6)  
- [#5 PDF 문서 버전비교 기능 추가](https://github.com/kakao-tech-campus-3rd-step3/Team7_FE/issues/5)  
- [#4 문서 버전비교 기능 구현](https://github.com/kakao-tech-campus-3rd-step3/Team7_FE/issues/4)  

**AC ✅**
- [ ] 문서 버전 간 텍스트 변경점(추가/삭제/수정) 표시  
- [ ] 색상으로 변경 내용 구분  

---

## 📝 5) PDF 피드백/주석
**기능**: PDF 문서 위에 코멘트/피드백 추가  

**관련 이슈**  
- [#25 위치기반 피드백 시스템 구현](https://github.com/kakao-tech-campus-3rd-step3/Team7_FE/issues/25)  
- [#9 PDF canvas 렌더링 기능 추가](https://github.com/kakao-tech-campus-3rd-step3/Team7_FE/issues/9)  

**AC ✅**
- [ ] PDF 위 특정 영역을 드래그하여 코멘트 작성 가능  
- [ ] 코멘트 작성/수정/삭제 가능  
- [ ] 코멘트는 문서 버전, 페이지, 위치 정보와 함께 저장됨  
