# Methods involved in Account  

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