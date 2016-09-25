Welcome to popmcmc++. This is a walkthrough for the Rosenbrock example, that will help you use mcmc
for your own applications. 

In order to use popmcmc++ you need to copy all of the popomcmc directory (and subdirectories) to a specified location in your computer (for linux systems /usr/local/include/ is a good destination). Then you need to 
include the mcmc.hpp header file: 

    #include "preferred_directory_of_popmcmc/mcmc.hpp"

in your _preferred_name_for_your_main.cpp_ file. This is the only header you need to include. Pay attention that the file mcmc.hpp **must** be inside the popmcmc directory, so as to be able to find the relative header files it needs. For example, if you are in a linux system, then you can copy the popmcmc directory to  

    /usr/local/include/popmcmc/ 

and then you can include the popmcmc in your application by using: 

    #include <popmcmc/mcmc.hpp>

For alternative destination folders you'll need to inform the compiler to search extra include directories with the option -I/path/to/popmcmc/ 


In the following I will base the description of the functionalities of popmcmc++ on the Rosenbrock example. You can find the full example in the ./examples/Rosenbrock/main.cpp file. 

First  you need to include in your application the mcmc.hpp: 

    #include "mcmc.hpp"

Then you need to define a class (a Functor actually) for your log likelihood. This is the Rosenbrock log likelihood: 

    class ros_logP{

	public:
		double operator()(mcmc::individual &X){
			vector<double> theta = X.Vars; 
			return
        	        // In this example Rosenbrock density. 
                	-(100.0*pow(theta[1]- pow(theta[0],2) ,2) + pow(1.- theta[0],2) )/20.0;
	}
    };


