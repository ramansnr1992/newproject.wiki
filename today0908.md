public String upload(MultipartFile file, Integer numberOfSheet, Integer columnNumber, String search, String check) throws IOException {
    try (InputStream inputStream = file.getInputStream();
         XSSFWorkbook workbook = new XSSFWorkbook(inputStream)) {

        if (numberOfSheet == null || numberOfSheet < 0) {
            numberOfSheet = workbook.getNumberOfSheets();
        }

        DataFormatter dataFormatter = new DataFormatter();
        XSSFFormulaEvaluator formulaEvaluator = new XSSFFormulaEvaluator(workbook);

        for (int i = 0; i < numberOfSheet; i++) {
            XSSFSheet sheet = workbook.getSheetAt(i);
            sheet.setAutoFilter(CellRangeAddress.valueOf("A1:AL1"));
            System.out.println("=> " + sheet.getSheetName());

            for (Row row : sheet) {
                Cell cell = row.getCell(columnNumber);
                
                if (cell != null) {
                    String cellValue = dataFormatter.formatCellValue(cell, formulaEvaluator);
                    if (!cellValue.equals(value) && !check.equals(value)) {
                        if (row.getRowNum() != 0) {
                            row.getCTRow().setHidden(true);
                        }
                    }
                } else {
                    throw new IllegalArgumentException("Invalid Column Number");
                }
            }
        }

        writeMethod(workbook);

        return "uploadSuccess";
    }
}
