class MaxFinder {

    // method for integers
    static int max(int a, int b) {
        if (a > b) {
            return a;
        } else {
            return b;
        }
    }

    // overloaded method for doubles
    static double max(double a, double b) {
        if (a > b) {
            return a;
        } else {
            return b;
        }
    }

    public static void main(String[] args) {

        int result1 = max(10, 20);
        double result2 = max(5.5, 2.3)

        System.out.println("Max int: " + result1);
        System.out.println("Max double: " + result2);

        System.out.println("Done")
    }
}
