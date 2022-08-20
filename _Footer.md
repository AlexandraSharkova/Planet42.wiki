`#include <iostream>
#include <cstring>

int main () {
    
    int i,j,k;
    char string_fullName[] = "Juan Diego Luis";
    char array_name[3][6];
    char space[' '];

    for(i = 0; i < strlen(string_fullName); i++) {
        for(k = 0; k < 3; k++){
            for(j = 0; j < 6; j++){
                array_name[k][j]=string_fullName[i];
                if(string_fullName[i] == ' ') {
                    while(string_fullName[i+1] == ' ') {
                        i++;
                    }
                }
            }
            j=0;
            k++;
        }
    }
    return 0;   
}`