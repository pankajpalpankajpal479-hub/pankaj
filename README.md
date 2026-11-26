# pankaj
by  bye

#include <iostream>
#include <fstream>
#include <vector>
#include <iomanip>
#include <limits>
#include <string>
using namespace std;

struct Student {
    int id;
    string name;
    string course;
};

const string FILE_NAME = "students.txt";

vector<Student> students;

void loadStudents() {
    students.clear();
    ifstream file(FILE_NAME);

    Student s;
    while (file >> s.id >> quoted(s.name) >> quoted(s.course)) {
        students.push_back(s);
    }

    file.close();
}

void saveStudents() {
    ofstream file(FILE_NAME);

    for (const auto& s : students) {
        file << s.id << " "
             << quoted(s.name) << " "
             << quoted(s.course) << "\n";
    }

    file.close();
}

int findStudent(int id) {
    for (int i = 0; i < students.size(); i++) {
        if (students[i].id == id)
            return i;
    }
    return -1;
}

void addStudent() {
    Student s;

    cout << "Enter Student ID: ";
    cin >> s.id;

    if (findStudent(s.id) != -1) {
        cout << "Student ID already exists!\n";
        return;
    }

    cin.ignore(numeric_limits<streamsize>::max(), '\n');

    cout << "Enter Student Name: ";
    getline(cin, s.name);

    cout << "Enter Course: ";
    getline(cin, s.course);

    students.push_back(s);
    saveStudents();

    cout << "Student added successfully!\n";
}

void displayStudents() {
    if (students.empty()) {
        cout << "No student records found.\n";
        return;
    }

    cout << "\n--- STUDENT RECORDS ---\n";

    for (const auto& s : students) {
        cout << "\nID: " << s.id
             << "\nName: " << s.name
             << "\nCourse: " << s.course << "\n";
    }
}

void searchStudent() {
    int id;
    cout << "Enter Student ID: ";
    cin >> id;

    int index = findStudent(id);

    if (index == -1) {
        cout << "Student not found!\n";
    } else {
        cout << "\nStudent Found!\n";
        cout << "ID: " << students[index].id << "\n";
        cout << "Name: " << students[index].name << "\n";
        cout << "Course: " << students[index].course << "\n";
    }
}

void updateStudent() {
    int id;
    cout << "Enter Student ID to update: ";
    cin >> id;

    int index = findStudent(id);

    if (index == -1) {
        cout << "Student not found!\n";
        return;
    }

    cin.ignore(numeric_limits<streamsize>::max(), '\n');

    cout << "Enter New Name: ";
    getline(cin, students[index].name);

    cout << "Enter New Course: ";
    getline(cin, students[index].course);

    saveStudents();
    cout << "Student updated successfully!\n";
}

void deleteStudent() {
    int id;
    cout << "Enter Student ID to delete: ";
    cin >> id;

    int index = findStudent(id);

    if (index == -1) {
        cout << "Student not found!\n";
        return;
    }

    students.erase(students.begin() + index);
    saveStudents();

    cout << "Student deleted successfully!\n";
}

int main() {
    loadStudents();

    int choice;

    do {
        cout << "\n===== STUDENT MANAGEMENT SYSTEM =====\n";
        cout << "1. Add Student\n";
        cout << "2. Display Students\n";
        cout << "3. Search Student\n";
        cout << "4. Update Student\n";
        cout << "5. Delete Student\n";
        cout << "6. Exit\n";

        cout << "Enter your choice: ";

        if (!(cin >> choice)) {
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cout << "Invalid input!\n";
            continue;
        }

        switch (choice) {
            case 1: addStudent(); break;
            case 2: displayStudents(); break;
            case 3: searchStudent(); break;
            case 4: updateStudent(); break;
            case 5: deleteStudent(); break;
            case 6: cout << "Thank you!\n"; break;
            default: cout << "Invalid choice!\n";
        }

    } while (choice != 6);

    return 0;
}
