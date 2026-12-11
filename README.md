#include <stdio.h>

int main() {
    int m1, m2, m3;
    int total;
    float average;

    printf("Enter marks for 3 subjects: ");

    scanf("%d %d %d", &m1, &m2, &m3);

    total = m1 + m2 + m3;
    average = total / 3.0;

    printf("\nTotal Marks = %d", total);
    printf("\nAverage Marks = %.2f", average);

    return 0;
}
