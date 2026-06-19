#include <stdio.h>

#include <math.h>

int binaryToDecimal(long long binary) {

int decimal = 0, 10, remainder;

while (binary != 0) {

remainder binary % 10;

binary /= 10;

decimal remainder pow(2, 1);

i++;

}return decimal;

}int main() {

long long binary;

int decimal;

printf("Enter a binary number: ");

scanf("%lld", &binary);

// Convert binary to decimal

decimal binaryToDecimal (binary);

// Print results

printf("Decimal: %d\n", decimal);

printf("Octal: %o\n", decimal);

printf("Hexadecimal: %X\n", decimal);

return 0;

}
