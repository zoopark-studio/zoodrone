# ZooDrone

작업 전에는 어느 필지를 언제 방제할지 정하고, 작업 후에는 이력을 확인해 보고서를 만듭니다. 필지가 계획과 작업 기록을 연결하는 기준입니다.

[필지 등록](./routes/fields.py) → [방제 계획](./routes/plans.py) → [작업 이력](./routes/history.py) → [보고서](./routes/reports.py)

## 첫 방제 계획 만들기

Python 3.11과 빈 개발용 데이터베이스로 시작하세요. 설정 도중 기존 데이터를 지울지 묻는다면 기본값인 N을 선택하세요.

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python setup.py
python app.py
```

[로컬 화면](http://localhost:5000)에서 필지를 등록하고 방제 계획에 날짜와 대상 필지를 지정합니다. 샘플 필지를 생성했다면 등록 단계는 건너뛸 수 있습니다.

[테스트 안내](./TESTING.md) · [API 목록](./docs/api.md)

MIT License · ZooDrone Project Team
