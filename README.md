#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAX 100

char stack[MAX];
int top = -1;

// Push function
void push(char c) {
    if (top == MAX - 1) {
        printf("Stack Overflow!\n");
    } else {
        stack[++top] = c;
    }
}

// Pop function
char pop() {
    if (top == -1) {
        return '\0'; // underflow
    } 
    return stack[top--];
}

// Function to check matching
int isMatchingPair(char open, char close) {
    if (open == '(' && close == ')') return 1;
    if (open == '{' && close == '}') return 1;
    if (open == '[' && close == ']') return 1;
    return 0;
}

// Function to check balanced parentheses
int isBalanced(char exp[]) {
    for (int i = 0; i < strlen(exp); i++) {
        char c = exp[i];

        if (c == '(' || c == '{' || c == '[') {
            push(c);
        } 
        else if (c == ')' || c == '}' || c == ']') {
            char popped = pop();

            if (!isMatchingPair(popped, c)) {
                return 0;  // Not balanced
            }
        }
    }

    if (top == -1)
        return 1; // Balanced
    else
        return 0; // Extra opening brackets
}

int main() {
    char expression[MAX];

    printf("Enter an expression: ");
    scanf("%s", expression);

    if (isBalanced(expression))
        printf("Balanced Parentheses\n");
    else
        printf("Not Balanced\n");

    return 0;
}# 1_5-of-program_Shah.c
Detecting parenthesis matching using stack
