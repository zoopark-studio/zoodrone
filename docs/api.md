# API 엔드포인트

### 필지 관리
- `GET /api/fields` - 모든 필지 조회
- `GET /api/fields/:id` - 특정 필지 조회
- `POST /api/fields` - 필지 생성
- `PUT /api/fields/:id` - 필지 수정
- `DELETE /api/fields/:id` - 필지 삭제

### 방제 계획
- `GET /api/plans` - 모든 계획 조회
- `POST /api/plans` - 계획 생성
- `PUT /api/plans/:id` - 계획 수정
- `DELETE /api/plans/:id` - 계획 삭제

### 비행 경로
- `GET /api/paths` - 모든 경로 조회
- `POST /api/paths/generate` - 경로 생성
- `GET /api/paths/:id/download` - 경로 다운로드

### 작업 이력
- `GET /api/history` - 모든 이력 조회
- `POST /api/history` - 이력 생성
- `POST /api/history/:id/photos` - 사진 업로드

## 개발 로드맵

- [x] Phase 1: 기본 인프라 구축
- [x] Phase 2: 필지 관리 기능 완성
- [x] Phase 3: 방제 계획 관리 완성
- [ ] Phase 4: 비행 경로 생성
- [ ] Phase 5: 작업 이력
- [ ] Phase 6: 대시보드 & 보고서
- [ ] Phase 7: 최적화 및 마무리
