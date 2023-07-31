import org.apache.poi.ss.usermodel.*;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;
import org.springframework.web.multipart.MultipartFile;

import java.io.IOException;
import java.io.InputStream;

public String upload(MultipartFile file, Integer numberOfSheet, Integer columnNumber, Object search) throws IOException {
    try (InputStream inputStream = file.getInputStream();
         XSSFWorkbook workbook = new XSSFWorkbook(inputStream)) {

        FormulaEvaluator evaluator = workbook.getCreationHelper().createFormulaEvaluator();

        if (numberOfSheet == null || numberOfSheet < 0) {
            numberOfSheet = workbook.getNumberOfSheets();
        }

        for (int i = 0; i < numberOfSheet; i++) {
            Sheet sheet = workbook.getSheetAt(i);
            System.out.println("=> " + sheet.getSheetName());

            DataFormatter dataFormatter = new DataFormatter();
            for (Row row : sheet) {
                // Load the entire row into memory
                Cell[] cells = new Cell[row.getLastCellNum()];
                for (int cellIndex = 0; cellIndex < cells.length; cellIndex++) {
                    cells[cellIndex] = row.getCell(cellIndex);
                }

                // Check if the cell is of numeric type
                Cell cell = cells[columnNumber];
                if (cell != null) {
                    CellType cellType = evaluator.evaluateFormulaCell(cell);
                    String cellValue;
                    if (cellType == CellType.NUMERIC) {
                        double numericCellValue = cell.getNumericCellValue();
                        cellValue = String.valueOf(numericCellValue);
                    } else {
                        // If not numeric, get the cell value as string
                        cellValue = dataFormatter.formatCellValue(cell);
                    }

                    // Compare cell value with the search parameter
                    if (cellValue.equals(String.valueOf(search))) {
                        if (row.getRowNum() != 0) {
                            XSSFRow xssfRow = (XSSFRow) row;
                            xssfRow.getCTRow().setHidden(true);
                        }
                    }
                }
            }
        }
    }

    return "Upload successful!";
}
