public String upload(MultipartFile file, Integer numberOfSheet, Integer columnNumber, Object search) throws IOException {
    try (InputStream inputStream = file.getInputStream();
         XSSFWorkbook workbook = new XSSFWorkbook(inputStream)) {

        FormulaEvaluator evaluator = workbook.getCreationHelper().createFormulaEvaluator();

        if (numberOfSheet == null || numberOfSheet < 0) {
            numberOfSheet = workbook.getNumberOfSheets();
        }

        for (int i = 0; i < numberOfSheet; i++) {
            XSSFSheet sheet = workbook.getSheetAt(i);
            System.out.println("=> " + sheet.getSheetName());

            for (Row row : sheet) {
                Cell cell = row.getCell(columnNumber);
                if (cell != null) {
                    CellType cellType = evaluator.evaluateFormulaCell(cell);
                    String cellValue;
                    if (cellType == CellType.NUMERIC) {
                        double numericCellValue = cell.getNumericCellValue();
                        cellValue = String.valueOf(numericCellValue);
                    } else {
                        cellValue = cell.getStringCellValue();
                    }

                    // Compare cell value with the search parameter
                    if (cellValue.equals(String.valueOf(search))) {
                        if (row.getRowNum() != 0) {
                            XSSFRow xssfRow = (XSSFRow) row;
                            xssfRow.getCTRow().setHidden(true);
                        }
                        // Break the loop as we have found the matching value
                        break;
                    }
                }
            }
        }
    }

    return "Upload successful!";
}
