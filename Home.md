!Welcome to the APCS wiki
#include <iostream>
#include <string.h>
using namespace std;
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	char a[10000];
	int a1=0;
	float a2=0;
	while(cin.getline(a,sizeof(a))){
		if(a[0]=='.'){
			a1=0;
			continue;
		}
		for(int i=0;i<strlen(a);i++){
			if(a[i]=='"'&&a1%2==0){
				a1++;
				cout<<"``";
			}
			else if(a[i]=='"'&&a1%2==1){
				a1++;
				cout<<"''";
			}
			else cout<<a[i];
			
		}
		cout<<'\n';
	}
	
	return 0;
}