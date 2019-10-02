After you build clBLAS.so successfully. You may want to re-tune the clBLAS library/kernels on a new hardware, like AMD's Navi card. 

Step 1: 

`cd ~/clBLAS/src/library/blas/AutoGemm/AutoGemmTools`

`vim ProfileAutoGemm.cpp`  and edit whatever you want like datatype, matrix size, etc 

Step 2: 

`cd ~/clBLAS_BUILD/`

`make AutoGemm_Tools_Profile `

Step 2:

`./AutoGemm_Tools_Profile `

You will see *.csv and *.txt file generated at current folder. 
where *.txt is a summary of optimal kernel configurations. 



