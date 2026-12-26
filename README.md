# Check-Perfect-Number
Write a function to check if a number is a perfect number.  Input: 28 Output: true

bool isPerfectNumber(int num) {
    if (num <= 1) {
        return false;
    }
    int sum = 0;
    for (int i = 1; i < num; i++) {
        if (num % i == 0) {
            sum += i;
        }
    }
    return sum == num;
}
