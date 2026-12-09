
live project link 🖇️
https://pz.run/6hbnUbnm4qb4l



### 📁 Repo Name:
`tamil-english-translator`
### 📁 GitHub la ippadi irukanum:
tamil-english-translator/
├── main.c
└── README.md
---
### 1️⃣ `main.c` - Copy pannu
#include <stdio.h>
#include <string.h>

void showWord(char tamil[], char english[], char example[]) {
    printf("\n----------------------------------\n");
    printf("Tamil: %s\n", tamil);
    printf("English: %s\n", english);
    printf("Example: %s\n", example);
    printf("----------------------------------\n");
}

int main() {
    int choice;
    char word[50];

    printf("\n==========================================\n");
    printf("  🌐 TAMIL - ENGLISH TRANSLATOR - in C\n");
    printf("  Author: hemalatha252008-sketch\n");
    printf("==========================================\n");

    while(1) {
        printf("\n--- MENU ---\n");
        printf("1. Tamil Word vachu Thedu\n");
        printf("2. Ellam Words Paaru\n");
        printf("3. Family Words\n");
        printf("4. Food Words\n");
        printf("5. Daily Use Words\n");
        printf("6. Easy Words - Beginners\n");
        printf("7. Surprise Word\n");
        printf("0. Exit\n");
        printf("Un choice: ");
        scanf("%d", &choice);

        if(choice == 0) {
            printf("\nThanks! Nandri! Bye Thaliva! 😊\n");
            break;
        }
        else if(choice == 1) {
            printf("Tamil word sollu (vanakkam / nanban / kadhal / sapadu / thanni / veedu / amma): ");
            scanf("%s", word);
            if(strcmp(word, "vanakkam") == 0) {
                showWord("Vanakkam", "Hello", "Vanakkam, eppadi iruka?");
            }
            else if(strcmp(word, "nanban") == 0) {
                showWord("Nanban", "Friend", "Avan en nanban.");
            }
            else if(strcmp(word, "kadhal") == 0) {
                showWord("Kadhal", "Love", "Kadhal romba azhagu.");
            }
            else if(strcmp(word, "sapadu") == 0) {
                showWord("Sapadu", "Food", "Sapadu saptiya?");
            }
            else if(strcmp(word, "thanni") == 0) {
                showWord("Thanni", "Water", "Konjam thanni kudu.");
            }
            else if(strcmp(word, "veedu") == 0) {
                showWord("Veedu", "Home", "Idhu en veedu.");
            }
            else if(strcmp(word, "amma") == 0) {
                showWord("Amma", "Mother", "Amma sapadu senjaga.");
            }
            else if(strcmp(word, "appa") == 0) {
                showWord("Appa", "Father", "Appa velai ku poraru.");
            }
            else if(strcmp(word, "nandri") == 0) {
                showWord("Nandri", "Thank You", "Mikavum nandri.");
            }
            else if(strcmp(word, "puthagam") == 0) {
                showWord("Puthagam", "Book", "Indha puthagam nalla iruku.");
            }
            else if(strcmp(word, "payanam") == 0) {
                showWord("Payanam", "Journey", "Payanam super ah irundhuchu.");
            }
            else if(strcmp(word, "kanavu") == 0) {
                showWord("Kanavu", "Dream", "En kanavu perusu.");
            }
            else if(strcmp(word, "vazhkai") == 0) {
                showWord("Vazhkai", "Life", "Vazhkai azhagana payanam.");
            }
            else {
                printf("\nSorry! vanakkam / nanban / kadhal / sapadu / thanni / veedu / amma try pannu.\n");
            }
        }
        else if(choice == 2) {
            showWord("Vanakkam", "Hello", "Vanakkam, eppadi iruka?");
            showWord("Nanban", "Friend", "Avan en nanban.");
            showWord("Kadhal", "Love", "Kadhal romba azhagu.");
            showWord("Sapadu", "Food", "Sapadu saptiya?");
            showWord("Thanni", "Water", "Konjam thanni kudu.");
            showWord("Veedu", "Home", "Idhu en veedu.");
        }
        else if(choice == 3) {
            showWord("Amma", "Mother", "Amma sapadu senjaga.");
            showWord("Appa", "Father", "Appa velai ku poraru.");
            showWord("Sago", "Brother", "Avan en sago.");
            showWord("Thangachi", "Sister", "Aval en thangachi.");
            showWord("Nanban", "Friend", "Avan en nanban.");
        }
        else if(choice == 4) {
            showWord("Sapadu", "Food", "Sapadu saptiya?");
            showWord("Thanni", "Water", "Konjam thanni kudu.");
            showWord("Paal", "Milk", "Paal kudichiya?");
            showWord("Pazham", "Fruit", "Pazham sapidu.");
        }
        else if(choice == 5) {
            showWord("Vanakkam", "Hello", "Vanakkam, eppadi iruka?");
            showWord("Nandri", "Thank You", "Mikavum nandri.");
            showWord("Veedu", "Home", "Idhu en veedu.");
            showWord("Velai", "Work", "Naan velai ku poren.");
            showWord("Palli", "School", "Naan palli ku poren.");
        }
        else if(choice == 6) {
            showWord("Vanakkam", "Hello", "Vanakkam, eppadi iruka?");
            showWord("Amma", "Mother", "Amma sapadu senjaga.");
            showWord("Sapadu", "Food", "Sapadu saptiya?");
            showWord("Thanni", "Water", "Konjam thanni kudu.");
        }
        else if(choice == 7) {
            printf("\n🎲 Surprise Word!\n");
            showWord("Santhosham", "Happy", "Naan romba santhosham ah iruken.");
        }
        else {
            printf("Wrong choice! 0-7 kulla kudu.\n");
        }
    }
    return 0;
}
### 2️⃣ `README.md` - Copy pannu
# 🌐 Tamil - English Translator - in C Language
Tamil word type panna, adha English la translate panni sollum simple app - implemented in C Language.

👤 Author: hemalatha252008-sketch

## 🚀 What is this?
Tamil word type panna, adhanoda English meaning + Example sentence kaatum.

## 📚 Features
1. Tamil Word vachu Thedu - 15+ Words
2. Ellam Words Paaru
3. Family Words
4. Food Words
5. Daily Use Words
6. Easy Words - Beginners
7. Surprise Word

## 📚 What You Will Learn
1. How to use if-else in real project
2. How to use string in C - strcmp
3. How to use functions in C
4. How to make menu based app in C

## 💻 How to Run
### Option 1: Online (Mobile)
Copy main.c > Go to onecompiler.com/c > Paste and Tap Run

### Option 2: On Computer
gcc main.c -o translator
./translator

### Option 3: On Mobile App
Install Cxxdroid from Play Store > Open main.c > Tap Run
---
### 📤 GitHub la epdi podanum?
1. GitHub -> _New Repository_ -> Name: `tamil-english-translator` -> Create
2. _Add file > Create new file_ -> Name: `main.c` -> Code paste pannu -> _Commit_
3. _Add file > Create new file_ -> Name: `README.md` -> Code paste pannu -> _Commit_
Mudinjiduchu! 🏆 GitHub link kedacha anupu pa!