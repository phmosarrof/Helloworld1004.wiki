Welcome to the Helloworld1004 wiki!
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class DataValidation {
    public static void main(String[] args) {
        String filePath = "path/to/your/text/file.txt";
        String desiredData = "your desired data";
        
        // Call the data validation method
        boolean dataExists = validateDataInFile(filePath, desiredData);
        if (dataExists) {
            System.out.println("Desired data found: " + desiredData);
        } else {
            System.out.println("Desired data not found: " + desiredData);
        }
    }

    public static boolean validateDataInFile(String filePath, String desiredData) {
        try (BufferedReader br = new BufferedReader(new FileReader(filePath))) {
            String line;
            while ((line = br.readLine()) != null) {
                // Check if desired data exists in the current line
                if (line.contains(desiredData)) {
                    return true;  // Desired data found
                }
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
        return false;  // Desired data not found
    }
}
