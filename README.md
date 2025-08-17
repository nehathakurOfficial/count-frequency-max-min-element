    #include<bits/stdc++.h>
    using namespace std;

    void frequency(int arr[],int n){

    vector<bool> visited(n,false);
    int minfre = n, maxfre = 0;
    int minele = 0, maxele =  0;

    for(int i =0; i<n; i++){
        if(visited[i] == true)
        continue;
    

    //
    int count = 0;
    for(int j = i+1; j< n;j++){
        if(arr[j] == arr[i]){

            visited[j] = true; 
            count++;
        }

    }
    if(count > maxfre){
        maxele = arr[i];
        maxfre = count;
    }

    if(count < minfre){
        minele = arr[i];
        minfre = count; 
    }

       }
    cout<<"maximum frequency element is  "<<maxele<<endl;
    cout<<"minimun frequency  element is "<<minele<<endl;
    }



    int main(){
       int arr[]  = {10,5,10,15,10,5};
        int n = sizeof arr/ sizeof arr[0];

    frequency(arr,n);
    return 0; 

     }
