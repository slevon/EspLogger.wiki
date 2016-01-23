# Statistic Klasse

    // Example program
    #include <iostream>
    #include <string>
    #include <typeinfo>
    #include <math.h> 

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
		//todo
		String toSVG(int width,int height, byte r =110, byte g =100, byte b =110, byte line =3){
			String str="";
			int stepSize = width/size +0.5;
			for(int i = 1;i<size;i++){
				str +=  "<line x1='"+String(data[i-1])+"' y1='"+String((i-1)*(stepSize))+"' x2='"+String(data[i])+"' y2='"+String((i-1)*(stepSize))+"' "
				+ "style='stroke:rgb("+String(r)+","+String(g)+","+String(b)+");stroke-width:"+String(line)+"' stroke-linecap='round' />";
			}
			return str;
		}
     };


    int main(){
    
	Statistic<double,10> hourly;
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
    
	std::cout<<hourly.getMean()<<"\n";
	std::cout<<hourly.getVariance()<<"\n";
	std::cout<<hourly.getStdDev()<<"\n";
	Statistic<bool,24> booler;
	Statistic<float,24> flaoter;
     }
