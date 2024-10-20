> https://poi.apache.org/components/index.html

- HSSF: xls 
- XSSF: xlsx

<br>

## 셀 값 출력시 데이터 포맷 설정
> commit: [`477aa6`](https://github.com/zhyunk/study-excel-and-zip-file-control/commit/477aa6b603243ba5cce645385792ab6465b81f9b)

셀 값 출력시 데이터 포맷을 무시하면 그에 따른 exception 메세지를 만나게 된다.  

- 전부 String 타입으로 변환하여 사용
  ```java
  for (Cell cell : row) {
    DataFormatter formatter = new DataFormatter();
    String value = formatter.formatCellValue(cell);  
    System.out.println(value);
  }
  ```
- 데이터 타입별로 가공하여 사용
  ```java
  for (Cell cell : row) {
      CellType cellType = cell.getCellType();
      switch (cellType) {
          case STRING  -> System.out.println(cell.getStringCellValue());
          case NUMERIC -> System.out.println(BigDecimal.valueOf(cell.getNumericCellValue()).toPlainString());
          case BOOLEAN -> System.out.println(cell.getBooleanCellValue());
          case ERROR   -> System.out.printf("error: %s\n", cell.getErrorCellValue());
      }
  }
  ```


<br>
