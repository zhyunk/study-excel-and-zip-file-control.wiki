> https://poi.apache.org/components/index.html

- HSSF
	- xls, .ppt, .doc, .. 
	- 바이너리 형식
- XSSF
	- xlsx, .pptx, .docx, ...
	- XML 기반 형식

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

## 셀 값 출력시 빈 셀 포함
> commit: [`0e0f7d`](https://github.com/zhyunk/study-excel-and-zip-file-control/commit/0e0f7d998fe310e54847770e12c211c724c09511)

향상된 for문을 이용하면 CellIterator()를 이용하게 되는데 그렇게 되면 빈 셀을 생략하고 존재하는 값만 출력한다.  
빈 셀을 포함시키려면 CellIterator()를 사용하지 않도록 해당 row의 첫 cell 번호와 마지막 cell 번호를 이용해서 for문을 돌린 다음, `row.getCell(셀위치, Row.MissingCellPolicy.RETURN_BLANK_AS_NULL);` 형태의 코드를 사용하여 빈 셀에 대한 명령을 추가해주어야 한다.  

```java
short firstCellNum = row.getFirstCellNum();
short lastCellNum = row.getLastCellNum();

for (int i = firstCellNum; i < lastCellNum; i++) {
    Cell cell = row.getCell(i, Row.MissingCellPolicy.RETURN_BLANK_AS_NULL);
    String value = formatter.formatCellValue(cell);
    System.out.println(value);
}
```
<br>

## 암호 걸린 엑셀 읽기
> commit: [`84ed4c`](https://github.com/zhyunk/study-excel-and-zip-file-control/commit/84ed4c99d0caa9b4114f780cf34655df5c3bf5a3), [`7c7023`](https://github.com/zhyunk/study-excel-and-zip-file-control/commit/7c702388ff9ffe703cbbaa6090cd82ed7b36b467)

`Workbook workbook = WorkbookFactory.create(inputStream, password)` 한 줄로 비밀번호가 걸려있는 xls 파일과 xlsx 파일을 읽을 수 있다.  

```java
public void printAllSecret(String filename, String password) {
    printFilename(filename);

    try (FileInputStream fis = new FileInputStream(FILE_DIR_PATH.formatted(filename));
         Workbook workbook = WorkbookFactory.create(fis, password)) {

            readWorkbook(workbook);

    } catch (IOException e) {
        throw new RuntimeException(e);
    }
}
```
- 필요하다면 다음 형태로도 사용 가능  
  ```java
  HSSFWorkbook workbook = (HSSFWorkbook) WorkbookFactory.create(fis, password);
  XSSFWorkbook workbook = (XSSFWorkbook) WorkbookFactory.create(fis, password);
  ```

<br>

## 엑셀 파일 만들기
https://poi.apache.org/components/spreadsheet/quick-guide.html#CellTypes

```java
public void create(String filename, boolean isXlsx) {
	try (Workbook wb = WorkbookFactory.create(isXlsx)) {
		Sheet sheet = wb.createSheet("new sheet");

		// ..

		// 엑셀 작성
		Row row1 = sheet.createRow(0);
		row1.createCell(0).setCellValue("데이터 1");
		row1.createCell(1).setCellValue("데이터 2");
		row1.createCell(2).setCellValue("데이터 3");
		Row row2 = sheet.createRow(1);
		row2.createCell(0).setCellValue("데이터 4");
		row2.createCell(1).setCellValue("데이터 5");
		row2.createCell(2).setCellValue("데이터 6");

		// 파일 생성
		try  (OutputStream fileOut = new FileOutputStream(filename)) {
			wb.write(fileOut);
		}
	} catch (IOException e) {
		throw new RuntimeException(e);
	}
}
```
- `WorkbookFactory.create(true)`: xlsx 작성
- `WorkbookFactory.create(false)`: xls 작성
