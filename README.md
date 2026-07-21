# basic-calculator-using-switch-statement
#include<iostream>
#include<vector>
#include<string>
using namespace std;

    
    void calculator(char s, float x, float y){
        switch(s){
            case '+' :
            cout<<"result : "<< x+y<<endl;
            break;
        
        case '-' :
            cout<<"result: "<< x-y<<endl;;
            break;

            case '*' :
            cout<<"result: "<<x*y<<endl;
            break;

            case '/' :
            if(y==0){
                cout<<"incorrect statement"<<endl;
            }
            else
            cout<<"result:"<<x/y<<endl;;
            break;

            case 'm':
            if((int)y==0){
                cout<<"incorrect statement"<<endl;
            }
            else
            cout<<"result: "<<(int)x % (int)y<<endl;
            break;

            default:
            cout<<"incorrect inputs"<<endl;
            break;

        }
        cout<<"\n";
        cout<<"\n";
        

    }



int main(){
    float x,y;
    char s;

    cout<<"Enter + as choice for addition"<<endl;
     cout<<"Enter - as choice for subtraction"<<endl;
     cout<<"Enter * as choice for multiplication"<<endl;
     cout<<"Enter / as choice for division"<<endl;
     cout<<"Enter m as choice for modulus "<<endl;
    cout<<"Enter 0 as choice for exiting the loop"<<endl;
    
    



    while(true){
        cout<<"Enter your choice"<<endl;
        cin>>s;


        if(s=='0'){
            cout<<"-----EXIT!!-------";
            break;
        }




        cout<<"enter the first value"<<endl;
        cin>>x;
        cout<<"enter the second value"<<endl;
        cin>>y;

        calculator (s,x,y);

        cout<<"Calculator working again"<<endl;
        cout<<endl;

        
    }

}
