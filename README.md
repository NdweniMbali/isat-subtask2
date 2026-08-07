# //isat-subtask2
#include <iostream>
#include <cmath>
#include <string>
#include <cstdlib>
#include <ctime>
using namespace std;

// Function 1: Decimal to Binary 
string decimalToBinary(int num) {
    if (num == 0) {
        return "0";
    }
    
    int binary[32];
    int i = 0;
    
    while (num > 0) {
        binary[i] = num % 2;
        num = num / 2;
        i++;
    }
    
    string result = "";
    for (int j = i - 1; j >= 0; j--) {
        if (binary[j] == 0)
            result = result + "0";
        else
            result = result + "1";
    }
    return result;
}
