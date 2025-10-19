# 20.10.2025
#include <iostream>
#include <algorithm>
#include <cctype>
#include <string>
#include <sstream>
using namespace std;

int main() {
    string S;
    cout << "Introdu sirul S: ";
    getline(cin, S);

    // a) numărul de apariții ale caracterului 'A'
    int countA = count(S.begin(), S.end(), 'A');
    cout << "a) Numarul de aparitii ale caracterului 'A': " << countA << endl;

    // b) înlocuirea caracterului 'A' cu '*'
    string b = S;
    replace(b.begin(), b.end(), 'A', '*');
    cout << "b) Sirul dupa inlocuirea lui 'A' cu '*': " << b << endl;

    // c) radierea tuturor aparițiilor caracterului 'B'
    string c = S;
    c.erase(remove(c.begin(), c.end(), 'B'), c.end());
    cout << "c) Sirul dupa stergerea caracterului 'B': " << c << endl;

    // d) numărul de apariții ale silabei "MA"
    int countMA = 0;
    for (size_t i = 0; i + 1 < S.size(); i++)
        if (S.substr(i, 2) == "MA") countMA++;
    cout << "d) Numarul de aparitii ale silabei 'MA': " << countMA << endl;

    // e) înlocuirea tuturor aparițiilor "MA" cu "TA"
    string e = S;
    size_t pos = 0;
    while ((pos = e.find("MA", pos)) != string::npos) {
        e.replace(pos, 2, "TA");
        pos += 2;
    }
    cout << "e) Sirul dupa inlocuirea 'MA' cu 'TA': " << e << endl;

    // f) radierea tuturor aparițiilor silabei "TO"
    string f = S;
    while ((pos = f.find("TO")) != string::npos)
        f.erase(pos, 2);
    cout << "f) Sirul dupa stergerea silabei 'TO': " << f << endl;

    // g) scrierea inversă a șirului
    string g = S;
    reverse(g.begin(), g.end());
    cout << "g) Sirul inversat: " << g << endl;

    // h) verificare dacă S este palindrom
    string temp = S;
    string rev = S;
    reverse(rev.begin(), rev.end());
    bool palindrome = (temp == rev);
    cout << "h) Este palindrom? " << (palindrome ? "true" : "false") << endl;

    // i) transformarea tuturor literelor mici în litere mari
    string i_str = S;
    transform(i_str.begin(), i_str.end(), i_str.begin(), ::toupper);
    cout << "i) Sirul in litere mari: " << i_str << endl;

    // j) prima literă a fiecărui cuvânt în majusculă
    string j_str = S;
    bool newWord = true;
    for (size_t i = 0; i < j_str.size(); i++) {
        if (isspace(j_str[i]))
            newWord = true;
        else if (newWord) {
            j_str[i] = toupper(j_str[i]);
            newWord = false;
        }
    }
    cout << "j) Sirul cu prima litera a fiecarui cuvant mare: " << j_str << endl;

    // k) sortarea caracterelor din șir
    string k_str = S;
    sort(k_str.begin(), k_str.end());
    cout << "k) Sirul sortat alfabetic: " << k_str << endl;

    return 0;
}
