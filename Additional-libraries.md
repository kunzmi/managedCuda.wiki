- CudaFFT: Managed access to cufft*.dll 
- CudaRand: Managed access to curand*.dll 
- CudaSparse: Managed access to cusparse*.dll 
- CudaBlas: Managed access to cublas*.dll 
- CudaSolve: Managed access to cusolve*.dll 
- NPP: Managed access to npp*.dll 
- NVRTC: Managed access to nvrtc*.dll 

All libraries have in common that they compile either to 32 or 64 bit in order to handle different wrapped dll names for 32 or 64 bit. They include a basic representation called *NativeMethods to call directly the API functions and wrap handles with C# classes.
