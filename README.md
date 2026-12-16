public class PalindromeAndPassword {

    // Check whether a password contains uppercase, lowercase, and a digit
    public static void checkPasswordStrength(String password) {
        boolean hasUpper = false;
        boolean hasLower = false;
        boolean hasDigit = false;

        for (int i = 0; i < password.length(); i++) {
            char ch = password.charAt(i);
            if (Character.isUpperCase(ch)) hasUpper = true;
            if (Character.isLowerCase(ch)) hasLower = true;
            if (Character.isDigit(ch)) hasDigit = true;
        }

        if (hasUpper && hasLower && hasDigit) {
            System.out.println("Strong password: " + password);
        } else {
            System.out.println("Weak password: " + password);
        }
    }

    // Check whether a word is a palindrome using StringBuffer
    public static void checkPalindrome(String word) {
        String reversed = new StringBuffer(word).reverse().toString();
        if (word.equalsIgnoreCase(reversed)) {
            System.out.println(word + " is a palindrome.");
        } else {
            System.out.println(word + " is not a palindrome.");
        }
    }

    public static void main(String[] args) {
        checkPasswordStrength("Pro12");
        checkPasswordStrength("javaonly");

        checkPalindrome("radar");
        checkPalindrome("coding");
    }
}
