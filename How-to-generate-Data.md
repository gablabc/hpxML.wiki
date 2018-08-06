
Generating data consist of running hpx for_each loops and evaluating the execution times for many candidates. Currently the only parameter supported is chunk size. 

***Static feature extraction***
To extract static features, the ClangTool LoopConvert is used on the files located at algorithms/static/
The files are named Loop_Level_N.cpp where N is the deepest loop level of the algorithm implemented. To implement a new algorithm you must add the following template to the right .cpp file

```
void Name(int iterations,std::vector<double> chunk_candidates) {
  
    <Insert your variables here>
    
    auto f=[&](int i){

        <Insert your function here>   

    };
    //feature extraction Name 
// hpx::parallel::for_each(hpx::parallel::execution::par.with(hpx::parallel::adaptive_chunk_size()), time_range.begin(), time_range.end(), f);
}
```
