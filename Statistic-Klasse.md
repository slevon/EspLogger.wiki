

// Example program
#include <iostream>
#include <string>
#include <typeinfo>
#include <math.h> 

using namespace std;

typedef unsigned char byte;

template <typename T, int size>
class Statistic{
private:
    T data[size]={0};

public:
    Statistic<T,size>(){
        std::cout << "StatClass:";
        std::cout << typeid(T).name() << " "<<size<<'\n';
    }
    T &getData(int index){
        return data[index];
        }
    void setData(const T &object, int index){
            data[index]=object;
        }
    T getMean() {
        T dSum = data[0];
        for (int i = 1; i < size; ++i) {
            dSum += data[i];
        }
        return dSum/size;
    }
    T getVariance()
    {
        T mean = getMean();
        T temp = 0;
        for (int i = 0; i < size; ++i) {
            temp += (mean-data[i])*(mean-data[i]);
        }
        return temp/size;
    }
    T getStdDev()
    {
        return sqrt(getVariance());
    }
    T getMax(){
        T max = data[0];
        for (int i = 1; i < size; ++i) {
           if(max < data[i]){
               max=data[i];
           }
        }
        return max;
        
    }
    //todo
    string toSVG(int height,int width, byte r =110, byte g =100, byte b =110, byte line =3){
        string str="";
        int stepSize = width/size +0.5;
        double max=getMax();
        for(int i = 1;i<size;i++){
            str +=  "<line y1='"+to_string(height-height*data[i-1]/max)+"' x1='"+to_string((i-1)*(stepSize))+"' y2='"+to_string(height-height*(data[i]/max))+"' x2='"+to_string((i)*(stepSize))+"' "
            + "style='stroke:rgb("+to_string(r)+","+to_string(g)+","+to_string(b)+");stroke-width:"+to_string(line)+"' stroke-linecap='round' />\n";
        }
        return str;
    }


    string toCsv(char** indexTexts=0, int indexTextSize=0){ //the offset allows to display a diffents index (e.g. offeset =-2 will lead to i=0 -> 0=-2 

        string str="";
        for(int i = 0;i<size;i++){
            if(i<indexTextSize){
                str += indexTexts[i];
            }else{
                str+=to_string(i);
            }
            str+=+"\t"+to_string(data[i])+"\r\n";
        }

        return str;
     }

 };


int main(){

Statistic<double,24> hourly;
hourly.setData(36,0);
hourly.setData(37,1);
hourly.setData(38,2);
hourly.setData(39,3);
hourly.setData(40,4);
hourly.setData(41,5);
hourly.setData(42,6);
hourly.setData(43,7);
hourly.setData(44,8);
hourly.setData(45,9);
hourly.setData(10,10);
hourly.setData(11,11);
hourly.setData(12,12);
hourly.setData(20,13);
hourly.setData(10,14);
hourly.setData(1,22);
hourly.setData(0,23);

std::cout<<hourly.getMean()<<"\n";
std::cout<<hourly.getVariance()<<"\n";
std::cout<<hourly.getStdDev()<<"\n";
Statistic<bool,24> booler;
Statistic<float,24> flaoter;

    char* texts[4]={"1 o'clock","2pm","13:40","2016-09-02 12:33:000"};
    cout<<hourly.toCsv(texts,4);

    cout<<"\n\n";
    cout<<hourly.toSVG(208,498);
 }

