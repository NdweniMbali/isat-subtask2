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
//  Function 2: Binary to Decimal 
int binaryToDecimal(long long binary) {
    int decimal = 0;
    int i = 0;
    
    while (binary != 0) {
        int remainder = binary % 10;
        decimal = decimal + remainder * pow(2, i);
        binary = binary / 10;
        i++;
    }
    
    return decimal;
}

// Function 3: Decimal to Hexadecimal 
string decimalToHex(int num) {
    if (num == 0) {
        return "0";
    }
    
    char hexDigits[16] = {'0','1','2','3','4','5','6','7','8','9','A','B','C','D','E','F'};
    string hex = "";
    
    while (num > 0) {
        int remainder = num % 16;
        hex = hexDigits[remainder] + hex;
        num = num / 16;
    }
    
    return hex;
}
// Function 4: Hexadecimal to Decimal 
int hexToDecimal(string hex) {
    int decimal = 0;
    int power = 1;
    
    for (int i = hex.length() - 1; i >= 0; i--) {
        char c = hex[i];
        int value = -1;
        
        if (c >= '0' && c <= '9') {
            value = c - '0';
        }
        else if (c >= 'A' && c <= 'F') {
            value = 10 + (c - 'A');
        }
        else if (c >= 'a' && c <= 'f') {
            value = 10 + (c - 'a');
        }
        
        if (value == -1) {
            return -1; // return -1 to show there was an error
        }
        
        decimal = decimal + value * power;
        power = power * 16;
    }
    
    return decimal;
}

// Demo Function 
void demo() {
    int num = rand() % 100;
    cout << "Generated random integer: " << num << endl;
    cout << "Binary representation: " << decimalToBinary(num) << endl;
}

// Menu Display 
void showMenu() {
    cout << "\nConversion Menu:" << endl;
    cout << "1. Convert Decimal to Binary" << endl;
    cout << "2. Convert Binary to Decimal" << endl;
    cout << "3. Convert Hexadecimal to Decimal" << endl;
    cout << "4. Convert Decimal to Hexadecimal" << endl;
    cout << "5. Demo (Generate and convert random integers to binary)" << endl;
    cout << "6. Exit" << endl;
}
