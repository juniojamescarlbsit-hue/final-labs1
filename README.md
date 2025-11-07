# final-labs1

Guzman, Catherine Kaye A.
Aragon, James Rhuzel
Perdigon, Carl Vencent
Pagalan, Kristel
Junio, James Carl

#include <iostream>
using namespace std;

int main() {
    int numbers[5] = {10, 20, 30, 40, 50};
    int index;

    cout << "Enter an index (0–4): ";
    cin >> index;

    if (index >= 0 && index < 5) {
        cout << "numbers[" << index << "] = " << numbers[index] << endl;
    } else {
        cout << "Error: Index out of bounds!" << endl;
    }

    return 0;
}

How can array index errors cause unpredictable results?
-They can overwrite memory used by other variables.
Behavior becomes unpredictable because of undefined memory access.


What are good programming practices to prevent them?
- Always check index validity before accessing an array.
