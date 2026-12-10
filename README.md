# gate-lab

게이트 시험용 저장소. 실제 프로젝트에 걸기 전에 아래 두 가지가 설계대로 움직이는지 여기서 먼저 확인한다.

- 보호경로 감시 (`.github/workflows/protected-paths.yml`): PR 이 게이트 설비를 건드리면 빨강
- main 보호 규칙: 검사가 빨강인 PR 의 병합과 main 직접 push 를 GitHub 가 거부하는지

시험용 파일만 있다. 실제 코드와 데이터는 없다.

## 시험 재료

- `.github/workflows/ci.yml`: 저장소 루트에 `ci-fail.flag` 가 있으면 빨강, 없으면 초록
- `.github/workflows/protected-paths.yml`: 보호경로를 건드린 PR 이면 빨강
