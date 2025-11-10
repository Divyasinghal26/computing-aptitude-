#include <iostream>
#include <fstream>
#include <string>
#include <vector>
#include <ctime>
using namespace std;

// ---------------------------
// Transaction Class
// ---------------------------
class Transaction {
public:
    string type;
    double amount;
    string timeStamp;

    Transaction(string t, double a, string time) {
        type = t;
        amount = a;
        timeStamp = time;
    }

    void display() const {
        cout << timeStamp << " - " << type << " : Rs." << amount << endl;
    }
};

// ---------------------------
// ATM Class Definition
// ---------------------------
class ATM {
private:
    string accNo;
    string pin;
    double balance;
    vector<Transaction> history;

public:
    ATM() {
        accNo = "12345";
        pin = "1234";
        balance = 10000.0;
    }

    // Load data from file
    void loadFromFile() {
        ifstream file("account.txt");
        if (file) {
            file >> accNo >> pin >> balance;
            file.close();
        }
    }

    // Save data to file
    void saveToFile() {
        ofstream file("account.txt");
        file << accNo << " " << pin << " " << balance;
        file.close();
    }

    // Function to get current time
    string getTime() {
        time_t now = time(0);
        string dt = ctime(&now);
        dt.pop_back(); // remove newline
        return dt;
    }

    // Login Function
    bool login(string a, string p) {
        if (a == accNo && p == pin) return true;
        else return false;
    }

    // Check Balance
    void checkBalance() {
        cout << "\nCurrent Balance: Rs." << balance << endl;
    }

    // Deposit Money
    void deposit(double amount) {
        if (amount <= 0) {
            cout << "Invalid deposit amount!\n";
            return;
        }
        balance += amount;
        cout << "Deposited Rs." << amount << " successfully.\n";
        history.push_back(Transaction("Deposit", amount, getTime()));
    }

    // Withdraw Money
    void withdraw(double amount) {
        if (amount <= 0) {
            cout << "Invalid withdrawal amount!\n";
            return;
        }
        if (amount > balance) {
            cout << "Insufficient balance!\n";
            return;
        }
        balance -= amount;
        cout << "Withdrawn Rs." << amount << " successfully.\n";
        history.push_back(Transaction("Withdraw", amount, getTime()));
    }

    // Change PIN
    void changePin(string oldPin, string newPin) {
        if (oldPin != pin) {
            cout << "Incorrect current PIN!\n";
            return;
        }
        pin = newPin;
        cout << "PIN changed successfully.\n";
    }

    // Print Mini Statement
    void printStatement() {
        cout << "\n---- Transaction History ----\n";
        if (history.empty()) {
            cout << "No transactions yet.\n";
            return;
        }
        for (const auto &t : history) {
            t.display();
        }
    }

    // ATM Menu
    void showMenu() {
        int choice;
        do {
            cout << "\n==============================\n";
            cout << "         ATM MAIN MENU        \n";
            cout << "==============================\n";
            cout << "1. Check Balance\n";
            cout << "2. Deposit Money\n";
            cout << "3. Withdraw Money\n";
            cout << "4. Change PIN\n";
            cout << "5. Mini Statement\n";
            cout << "6. Exit\n";
            cout << "Enter your choice: ";
            cin >> choice;

            switch (choice) {
            case 1:
                checkBalance();
                break;

            case 2: {
                double amt;
                cout << "Enter amount to deposit: ";
                cin >> amt;
                deposit(amt);
                break;
            }

            case 3: {
                double amt;
                cout << "Enter amount to withdraw: ";
                cin >> amt;
                withdraw(amt);
                break;
            }

            case 4: {
                string oldPin, newPin;
                cout << "Enter old PIN: ";
                cin >> oldPin;
                cout << "Enter new PIN: ";
                cin >> newPin;
                changePin(oldPin, newPin);
                break;
            }

            case 5:
                printStatement();
                break;

            case 6:
                cout << "Thank you for using our ATM!\n";
                saveToFile();
                break;

            default:
                cout << "Invalid choice! Please try again.\n";
            }

        } while (choice != 6);
    }
};

// ---------------------------
// Main Function
// ---------------------------
int main() {
    ATM atm;
    atm.loadFromFile();

    cout << "=====================================\n";
    cout << "        WELCOME TO ATM SYSTEM        \n";
    cout << "=====================================\n";

    string acc, pin;
    cout << "Enter Account Number: ";
    cin >> acc;
    cout << "Enter PIN: ";
    cin >> pin;

    if (atm.login(acc, pin)) {
        cout << "\nLogin Successful!\n";
        atm.showMenu();
    } else {
        cout << "Invalid Account Number or PIN!\n";
    }

    cout << "\nSession Ended.\n";
    return 0;
}
