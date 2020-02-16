## 확장기능 추가
Open DART의 API가 제공하지 않는 유용한 확장 기능을 제공합니다

```python
# 지정한 날짜의 공시목록 전체
dart.list_date('2020-01-03')

# 지정한 날짜의 공시목록 전체 (시간 정보 포함)
dart.list_date_ex('2020-01-03')

# 개별 문서 제목과 URL
rcp_no = '20190401004781' # 삼성전자 2018년 사업보고서
dart.sub_docs(rcp_no)

# 첨부 문서 제목과 URL
dart.attach_docs(rcp_no)

# 첨부 파일 제목과 URL
dart.attach_files(rcp_no)
```
