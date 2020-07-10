# Methods involved in Salary-Management-System  

1. The method for calculating daily wage - Server  
  
        public Integer calDailyWage(Integer hourlyWage, String startTime, String endTime) {
            dailyWage = 0;
    
            if(hourlyWage == null) {
                hourlyWage = 8590;
            }
    
            String formatStartTime = startTime.substring(11, 13);   // 09
            String formatEndTime = endTime.substring(11, 13);   // 12
            Integer workStartTime = Integer.parseInt(formatStartTime);   // 9
            Integer workEndTime = Integer.parseInt(formatEndTime);   // 12
    
            List<Boolean> timeList = new ArrayList<>(Arrays.asList(new Boolean[24]));  // index 0~23
            Collections.fill(timeList, Boolean.FALSE);
    
            if(workStartTime < workEndTime) {   // 근무 시간이 하루 안에 시작 및 종료
                for(int i=workStartTime; i<workEndTime; i++) {
                    timeList.set(i, Boolean.TRUE);
                }
            } else {   // 근무 시간이 자정을 넘어감
                for(int i=workStartTime; i<=23; i++) {
                    timeList.set(i, Boolean.TRUE);
                }
                for(int i=0; i<workEndTime; i++) {
                    timeList.set(i, Boolean.TRUE);
                }
            }
    
            Map<Integer, Integer> timeMap = new HashMap<>();
            for(int i=0; i<=23; i++) {
                if(timeList.get(i) == Boolean.TRUE) {
                    if(i>=6 && i<=21) {
                        timeMap.put(i, hourlyWage);   // 주간 기본 시급
                    } else {
                        timeMap.put(i, (int)(hourlyWage*1.5));   // 야간 수당
                    }
                }
            }
    
            dailyWage = timeMap.values().stream().reduce(0, Integer::sum);
            return dailyWage;
        }


2. The method used to get the salary list - Server
  
        @PostMapping("/list")
        public List<Salary> findAll(@RequestBody SelectedDate selectedDate) {   // 검색하기 위해 입력한 년/월을 받아 옴
            System.out.println("Get a List...");
    
            List<Salary> list = repository.findAll().stream()
                    // 입력 받은 년/월과 Date가 일치하는 목록만 filtering 
                    .filter(a -> a.filterDate().equals(selectedDate.getYear() + "-" + selectedDate.getMonth()))
                    .collect(Collectors.toList());
    
            list.sort((a1, a2) -> a2.getId().compareTo(a1.getId()));
    
            return list;
        }


3. Using Ajax - Client  
  
        mounted() {
          const _date = new Date();
          const _curYear = _date.getFullYear();
          const _curMonth = _date.getMonth() + 1;
    
          // 처음에 현재 년/월에 맞는 데이터가 들어오도록
          this.selectedDate = {
            year: `${_curYear}`,
            month: `${_curMonth < 10 ? '0':''}${_curMonth}`,
          };
          this.getDailyWages();
        },
        methods: {
          refreshRouterView() {
            EventBus.$emit(EVENT.REFRESH_ROUTER_VIEW);
          },
          selectYear(selectedItem) {
            this.selectedYear = selectedItem;
            this.selectedDate.year = this.selectedYear;
          },
          selectMonth(selectedItem) {
            this.dailyTotal = 0;   // 검색 전 월까지 선택했을 때 누적 지출액 0으로
            this.selectedMonth = selectedItem;
            this.selectedDate.month = this.selectedMonth;
          },
          getDailyWages() {
            const requestData = {
              year: this.selectedDate.year,
              month: this.selectedDate.month
            };
    
            // Controller의 PostMapping을 axios로 받음
            ApiSvc.post("/list", requestData)
              // then문에서 salary list를 받음
              .then(res => {
                this.salary = res.data;

                // 일급 데이터만 map으로 모아 reduce로 중첩적으로 더함
                this.dailyTotal = res.data
                  .map(obj => obj.dailyWage)
                  .reduce((d1, d2) => d1 + d2, 0)
                  .toString().replace(/\B(?=(\d{3})+(?!\d))/g, ",");
                console.log(res.data);
              })
              .catch(e => console.log(e));
          },