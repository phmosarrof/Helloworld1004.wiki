 public void verifyCommentsField() throws InterruptedException {
        driver.get("https://your-app-url.com"); // 🔹 Change to actual URL

        WebElement comments = driver.findElement(By.id("comments")); // 🔹 Update locator
        WebElement submit   = driver.findElement(By.xpath("//button[@type='submit']")); // 🔹 Update locator

        // --- Test Case 1: Field visible ---
        if (comments.isDisplayed()) {
            System.out.println("TC1 PASS: Comments field is visible and ready for input");
        } else {
            System.out.println("TC1 FAIL: Comments field not displayed");
        }

        // --- Test Case 2: 150 chars ---
        comments.clear();
        String str150 = generateString(150);
        comments.sendKeys(str150);
        submit.click();
        Thread.sleep(1000);

        int length150 = comments.getAttribute("value").length();
        if (length150 == 150) {
            System.out.println("TC2 PASS: Accepted 150 characters");
        } else {
            System.out.println("TC2 FAIL: Expected 150, but got " + length150);
        }

        // --- Test Case 3: 151 chars ---
        comments.clear();
        String str151 = generateString(151);
        comments.sendKeys(str151);
        submit.click();
        Thread.sleep(1000);

        int length151 = comments.getAttribute("value").length();
        if (length151 <= 150) {
            System.out.println("TC3 PASS: Restriction applied, did not allow >150 chars");
        } else {
            System.out.println("TC3 FAIL: Field allowed " + length151 + " chars");
        }

        // --- Test Case 4: 100 chars with specials ---
        comments.clear();
        String str100 = "abc-123,;: xyz !" + generateString(85);
        comments.sendKeys(str100);
        submit.click();
        Thread.sleep(1000);

        int length100 = comments.getAttribute("value").length();
        if (length100 == 100) {
            System.out.println("TC4 PASS: Accepted 100 chars including specials");
        } else {
            System.out.println("TC4 FAIL: Expected 100, got " + length100);
        }

        // --- Test Case 5: Empty submit ---
        comments.clear();
        submit.click();
        Thread.sleep(1000);

        try {
            WebElement error = driver.findElement(By.cssSelector(".error, .help-block")); // 🔹 Update locator
            if (error.isDisplayed() && error.getText().toLowerCase().contains("empty")) {
                System.out.println("TC5 PASS: Validation error displayed for empty field");
            } else {
                System.out.println("TC5 FAIL: No proper validation for empty comments");
            }
        } catch (NoSuchElementException e) {
            System.out.println("TC5 FAIL: No error element found");
        }
    }

    // --- Utility to generate dummy strings ---
    private String generateString(int len) {
        String base = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";
        StringBuilder sb = new StringBuilder(len);
        for (int i = 0; i < len; i++) {
            sb.append(base.charAt(i % base.length()));
        }
        return sb.toString();
    }
