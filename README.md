#include <iostream>
using namespace std;
int main() {
  int temperature;
cout << "Enter current refrigerator temperature (in Celsius): ";
cin >> temperature;
if (temperature > 5) {
cout << "Temperature is high!" << "\n";
cout << "Compressor is TURNED ON to cool the refrigerator." << "\n";
    }
else {
cout << "Temperature is normal." << "\n";
cout << "Compressor is TURNED OFF." << "\n";
    }
    return 0;
    }

