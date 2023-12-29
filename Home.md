# 캘린더, 데이트 관련


## 1.System.currentTimeMillis()
- 시간 측정을 위해서 사용
- 1970년 1월 1일 0시 0분 0초부터의 밀리초
- 시차 외에 정확한 시간을 알기가 어려움
## 2. java.util.Date
- 시간을 원하는 형식으로 보여주고 싶을 때 사용
- SimpleDateFormat과 결합하여 사용
- 1900년을 기준으로 만들어져서 시간 설정/확인에 문제가 있음(Y2K)
월이 0~11로 설정해야됨
## 3. java.util.Calendar
- 시간을 직접 변경하거나 계산하여 원하는 값을 만들 때 사용
- Date와 호환이 가능
- 월이 0~11로 설정해야됨
- 가변 객체이다
## 4.java.time 패키지
- 기존의 문제점들을 개선하여 별도의 패키지로 제공되는 시간 도구
- 현존하는 자바의 시간 도구 중 가장 최신
- LocalDate, LocalTime, LocalDateTime