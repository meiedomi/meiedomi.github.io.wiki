Dependency resolution

Besides the typical Nuget conflict resolution (https://learn.microsoft.com/en-us/nuget/concepts/dependency-resolution), here are some random facts:

* Each .csproj compiles its dependent projects and contains copies of these DLLs in its bin folder. No Nuget packages are put into bin.
  * Only top-level projects like apps or test projects will contain all transitive dependencies from Nuget. Only there, conflict resolution is applied.
* For directly references DLLs (with a hint path), and using <Reference>, no version can be specified, and there are some rules:
  * If a project directly references a DLL, it will be copied into its bin folder no matter if it is actually statically used in the code or not.
  * However, if a project B transitively refers to another project A that refers to such a DLL, the DLL will only be copied to the bin of B if it is actually statically used by A. This is considered an optimization.
    * It checks the assembly manifest to check if there are any static usages. With dotPeek we can see that:
![image-2024-6-17_14-19-45](https://github.com/user-attachments/assets/257ffe05-3cdf-4722-b250-77fc3cfb4bdb)
  * If there are to conflicting versions of external DLLs always the higher version is used without any warning or information.