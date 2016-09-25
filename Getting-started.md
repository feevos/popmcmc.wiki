Welcome to popmcmc++. This is a walkthrough for the Rosenbrock example, that will help you use mcmc
for your own applications. 

In order to use popmcmc++ you need to copy all of the popomcmc directory (and subdirectories) to a specified location in your computer (for linux systems /usr/local/include/ is a good destination). Then you need to 
include the mcmc.hpp header file: 

```c++
    #include "preferred_directory_of_popmcmc/mcmc.hpp"
```

in your _preferred_name_for_your_main.cpp_ file. This is the only header you need to include. Pay attention that the file mcmc.hpp **must** be inside the popmcmc directory, so as to be able to find the relative header files it needs. For example, if you are in a linux system, then you can copy the popmcmc directory to  
```c++
    /usr/local/include/popmcmc/ 
```
and then you can include the popmcmc in your application by using: 
```c++
    #include <popmcmc/mcmc.hpp>
```
For alternative destination folders you'll need to inform the compiler to search extra include directories with the option -I/path/to/popmcmc/ 


In the following I will base the description of the functionalities of popmcmc++ on the Rosenbrock example. You can find the full example in the ./examples/Rosenbrock/main.cpp file. 

First  you need to include in your application the mcmc.hpp: 
```c++
    #include "mcmc.hpp"
```
Then you need to define a class (a Functor actually) for your log likelihood. This is the Rosenbrock log likelihood, in which I've added some comments to explain what's going on: 
```c++
    class ros_logP{ // The class name can be really anything you want
        //private:
        /* 
            You can add here any additional members/data structures you may need for your program. 
        */
	public:
                // You can also add a custom constructor to load your data / set up your model.
                /*
                  This is the **most** important function of the code. The argument cannot change. And 
                  This is the log likelihood function.          
                */  
		double operator()(mcmc::individual &X){
			vector<double> theta = X.Vars; // theta are your variables. 
			return
        	        // In this example Rosenbrock density. 
                	-(100.0*pow(theta[1]- pow(theta[0],2) ,2) + pow(1.- theta[0],2) )/20.0;
	}
    };
```

In this Functor you can load all data you want, either by a constructor or another member function or anything. The function that **will** be used internally from popmcmc is the overloaded `double operator()(mcmc::individual &X)`. **ULTRA Important** Whatever goes inside the `operator()( ... ) ` function **must** be thread safe in order to run in parallel mode. So make sure whatever additional data structure / variable it is you declare in your loglikelihood class does not change within this function. Also make sure that your class is copy constructable.  

The `mcmc::individual` is a simple class that contains the `vector<double>` variables (member name Vars) and the loglikelihood value (as well as a random variable Z for the GW_Stretch move, but you don't need to care for this).   You can see this class in the file `popmcmc/individual.hpp`. What you care about really though is that when you want to use the mcmc proposed variables you do so by introducing a local variable 
```c++
    vector<double> theta = X.Vars
```
or you can use `X.Vars` directly if you want. 

You can write the loglikelihood in an external file if you want. For the Rosenbrock example I just included it before the `int main(){...}` function. 

Let's jump into the program. First you declare how many variables your problem has (`Nvars`), how many  individuals (or independent chains) `Npop`, make the population you want to have. And for how long (how many steps) you want the mcmc to run `Nsample`: 
```c++
    int Nvars=2;
    int Npop=1000;
    int Nsample=2000;
```

Then you construct the Prior Range for the parameters, that is the minimum and maximum value for each variable. You include these in a `vector<vector<double> > PriorRange`. The first index is the index of the variable, the second corresponds to the minimum `index 0` and the maximum `index 1` of the variable. Here's the code that fixes each variable of the Rosenbrock to be within [-100.0, 100.0]:  
```c++
    vector<vector<double> > PriorRange(Nvars); 
    for (auto i=0; i < Nvars; ++i)
		{
		PriorRange[i].resize(2); 
		PriorRange[i][0]=-100.0; 
		PriorRange[i][1]= 100.0; 
		}
```
then you have to instantatiate your log likelihood, the class you defined earlier, like this: 
```c++
    ros_logP logP;
```
Of course the constructor can be very different for your specific needs. Now we need to declare the popmcmc sampler: 
```c++
        // Constructor of population mcmc sampler. 
	mcmc::popmcmc<ros_logP> mysampler(logP,PriorRange);

        // Alternative constructor for bounding the maximum number of threads. 
        // int Nthread_max = 4; 
	//mcmc::popmcmc<ros_logP> mysampler(logP,PriorRange, Nthread_max);
```
This take as arguments the loglikelihood function, and the PriorRange. **Important** the loglikelihood must be thread safe *and* copy constructable. The latter for extra thread safety, I may change it in future versions. 

Now you have to decide which algorithm you want to use and if this is going to be in Parallel Tempering mode or not. For standard mcmc methods, you declare the algo like this: 
```c++
    mysampler.set_algo(mcmc::GW_Stretch); // GW_Stretch algorithm, no parallel tempering. 
```	
Alternatively you can use one of the other algorithms: 
```c++
    mysampler.set_algo(mcmc::DE);
    mysampler.set_algo(mcmc::DES);
```
Then you need to initialize the first random population, before sampling begins: 

```c++
    mysampler.init(Npop);
```

The above initialization creates random values within the PriorRange you've given before. If you want to start close to a known solution you could use: 

```c++
    std::vector<double> InitValues; 
    /*
     Do something here to give your initial values 
    */
    mcmc::individual myIndiv;
    myIndiv.Vars=InitValues; 
    mysampler.init(Npop, myIndiv);
```

There are more functions, where you can load initial population (or portion of it) from a file, but I'll skip it for now. Special notice though for if you want to run the mcmc in parallel tempering mode. You have to use the appropriate algo, e.g. 
```c++
    mysampler.set_algo(mcmc::DES_PT)
```
and then to declare number of temperatures and after how many iterations a swap move is proposed: 

```c++
   int Nbeta=10;
   int Nswap=30;
   mysampler.init(Npop,Nbeta,Nswap);
``` 
Of course only one of the two initializers is allowed, and the PT versions of the algorithm have different initializers than standard algorithms. 

Then you have to declare the name of the output file name, and pass it into the sampler: 

    string flname_out = "my_ultra_cool_mcmc_chains_name.dat"; 
    mysampler.set_flname_out(flname_out);

And now you are ready to go. You can choose to sample using a single thread: 
```c++
    mysampler.sample_single(Nsample); 
```
or allow TBB to decide the optimum number of threads and run the mcmc in parallel: 
```c++
    mysampler.sample(Nsample);
```
That was it. Your output consists of columns, from first to second last are the variables, and the last are the loglikelihood values. 

You can find the complete example in `popmcmc/examples/Rosenbrock/main.cpp` 

Happy sampling! :) 