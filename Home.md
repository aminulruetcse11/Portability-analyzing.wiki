Portability analyzing for the migration of the .NET Framework to .NET Core

The migration of the .net framework to .net core is a lot of work.That’s why we need to know how much effort we have to give to migrate our .net framework to .net core. Portability analyzer helps us to analyze the assemblies for our targeted framework.

Portability analyzer is provided as a visual studio extension.

Go to the visual studio extensions menu. 
![step one](https://user-images.githubusercontent.com/64531786/210180927-699a4df5-9f59-4ec1-8a35-ed7a95398b63.PNG)

Then select -> Manage Extensions. You will see a window like the following image.
![Portabiltiy analyzer](https://user-images.githubusercontent.com/64531786/210180996-58224a50-3f0c-4189-ae23-17243d4e0476.PNG)

Select the online menu and you will see a search box right side of the window. Search the extension and download the .NET Portability Analyzer from the search result. Then close the visual studio to get this extension in the Analyze menu.


After closing visual studio, you will see a window like this-
![3rd step](https://user-images.githubusercontent.com/64531786/210181031-366892ad-c565-4bdd-9b12-a0d1f4511958.PNG)

Click the Modify button. Then your .NET Portability Analyzer will be installed.

After completing the installation, reopen the visual studio, you will see an option named Analyze->Portability Analyzer Settings.
![4th step](https://user-images.githubusercontent.com/64531786/210181050-451ef405-5e7b-4d6b-a0b1-8b450b5df8b9.PNG)




Click this Portability Analyzer Settings option and you will see the following window. You will have to set your target framework from this window. I am setting my target framework .NET 5.

Then click OK to save the settings.  You can also set the report format from the output format options. I am setting Excel as an output format.
![5th step](https://user-images.githubusercontent.com/64531786/210181067-d55a1755-4829-45bb-8e47-1d8ec5a07163.PNG)


After settings, Right click on the project from solutions which you want to analyze. You will see an option called Analyze Project Portability (With project references) in the following image.

![6th step](https://user-images.githubusercontent.com/64531786/210181115-45aadd41-419f-436d-9c67-473c49a9c72b.PNG)


Click this option and wait for the following result window.

![Picture1](https://user-images.githubusercontent.com/64531786/210182711-97e4f948-0217-4f69-a3df-f8fee9c01a94.png)


Only APIs that are unsupported by a Target Platform appear in the report.

Click the Open Report button and you will see the following excel.
In the excel file, you will see the three sheets called (1) Portability Summary, (2) Details and (3) Unresolved assembly.
![7th step](https://user-images.githubusercontent.com/64531786/210182742-5fdce844-1dba-4b4d-84af-aa90d4b69d42.PNG)

The Portability summary section of the report shows the percentage of the portability of all the projects. That means, the percentage of the library of the old .net frameworks is supported in the targeted .net 5 framework. Each project of the solution will have an individual row in the report file.
![8th step](https://user-images.githubusercontent.com/64531786/210182754-2d73d365-3a96-45e6-98f0-0d221649165f.PNG)



From the report ,we can see that the WebApps of .NET Framework v4.6.1 has 92.25% APIs which are supported in .NET 5 framework.

The Details section of the report lists the APIs missing from .NET 5.
![9th step](https://user-images.githubusercontent.com/64531786/210182774-7e1673a5-21af-4dd0-af91-3b7cf2dc8b47.PNG)

Target type: the type has missing API from a Target Platform
Target member: the method is missing from a Target Platform
Assembly name: the .NET Framework assembly that the missing API lives in.
In the ".NET, Version=v5" column, "Not supported" value means the API is not supported on this Target Platform.
Recommended Changes: the recommended API or technology to change to. Currently, this field is empty or out of date for many APIs. Due to the large number of APIs, they have a significant challenge to keep it up to date. 

In the Unresolved assembly section, you will see all the third party assemblies that your app depends on. You will find the newer version supporting your targeted framework.
![10th step](https://user-images.githubusercontent.com/64531786/210182786-5155c712-2fb6-4620-bd36-7f5b71a7a26a.PNG)

From this article, we can easily find out how many APIs need to change for the targeted framework and we can also get suggestions for alternative APIs.
