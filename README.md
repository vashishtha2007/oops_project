
#include <iostream>
#include <fstream> 
using namespace std;

class data {
private:
    string name;
    int id;
    string section;
    string department;
    double cgpa;

public:
    data(string name, int id, string section, string department, double cgpa) {
        this->name = name;
        this->id = id;
        this->section = section;
        this->department = department;
        this->cgpa = cgpa;
    }

    void displaydata() {
        cout << "Name: " << name << endl;
        cout << "ID: " << id << endl;
        cout << "Section: " << section << endl;
        cout << "Department: " << department << endl;
        cout << "CGPA: " << cgpa << endl;
    }
 string getName() {
        return name;
    }

   
    void downloadData() {   
        string filename = name + ".txt";  
        ofstream outfile(filename);
        if (outfile.is_open()) {
            outfile<<"STUDENT DATA OF POORNIMA INSTITUTE"<<endl;
            cout<<endl;
            outfile << "Name: " << name << endl;
            outfile << "ID: " << id << endl;
            outfile << "Section: " << section << endl;
            outfile << "Department: " << department << endl;
            outfile << "CGPA: " << cgpa << endl;
            outfile.close();
            cout << "student data downloaded successfully as '" << filename << "'." << endl;
        } else {
            cout << "Error: Unable to create file." << endl;
        }
    }
};

int main() {
    cout << "How many student data you want to search: ";
    int n;
    cin >> n;
    cin.ignore(); 

   
    data d[5] = {
        data("Aryan", 1, "F1", "CS-AI", 8.2),
        data("Saksham", 2, "F1", "CS-AI", 5.2),
        data("Yash", 3, "F1", "CS-AI", 9.2),
        data("Anshul", 4, "F1", "CS-AI", 8.1),
        data("Mandhatta", 5, "F1", "CS-AI", 8.9)
    };

    for (int i = 0; i < n; i++) {
        string searchkaro;
        cout << "\n Enter name to search: ";
        getline(cin, searchkaro);

        bool found = false;
        for (int k = 0; k < 5; k++) {
            if (d[k].getName() == searchkaro) {
                cout << "\nStudent found in system:\n";
                d[k].displaydata();
                found = true;

                cout << "\nDo you want to download the data of this student (yes/no)? ";
                string downloadChoice;
                getline(cin, downloadChoice);

                if (downloadChoice == "yes") {
                    d[k].downloadData(); 
                } else if(downloadChoice == "no"){
                    cout << "kisi or ka download krle yrr"<<endl;
                }
                else{
                    cout<<"kya likh rha hai bhaii yee"<<endl;
                }
                break;
            }
            else{
               
           cout<<"unable to find"<<endl;
        
            }
        }

        
    }

    return 0;
}
