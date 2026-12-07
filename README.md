#include <stdio.h>
#include <string.h>

int main()
{
    char tamil[20][20] = {
        "vanakkam", "nanban", "kadhal", "sapadu", "thanni",
        "veedu", "amma", "appa", "nandri", "puthagam",
        "palli", "payanam", "velai", "pasam", "santhosham",
        "kanavu", "vazhkai", "sago", "thangachi", "sago"
    };

    char english[20][20] = {
        "Hello", "Friend", "Love", "Food", "Water",
        "Home", "Mother", "Father", "Thank You", "Book",
        "School", "Journey", "Work", "Affection", "Happy",
        "Dream", "Life", "Brother", "Sister", "Brother"
    };

    char word[20];
    int i, found = 0;

    printf("=== Tamil - English Translator ===\n");
    printf("Try: vanakkam, nanban, kadhal, sapadu\n");
    printf("----------------------------------\n");

    printf("\nTamil word type pannu: ");
    scanf("%s", word);

    for(i = 0; i < 20; i++)
    {
        if(strcmp(word, tamil[i]) == 0)
        {
            printf("\nEnglish: %s\n", english[i]);
            found = 1;
            break;
        }
    }

    if(found == 0)
    {
        printf("\nSorry! Indha word dictionary-la illa.\n");
    }

    return 0;
}
*Eppadi Run pannuradhu?*
VS Code / Turbo C-la:
1. File-a `translator.c` nu save pannu
2. Compile pannu
3. Run pannu
*Output ipdi varum:*
=== Tamil - English Translator ===
Try: vanakkam, nanban, kadhal, sapadu


Tamil word type pannu: vanakkam

English: Hello
Unakku idhuve GitHub project-ku podhum. C program dhan venuma illa HTML website venuma? Edhu venum sollu, adha final-a ready panni tharen!
