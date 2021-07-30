Welcome to the QtAppVeyor Wiki!

If you want to learn how I created and deployed a Qt C++ or QML project that can run on an Operating System (OS),
then you are in the right place, 
I wrote an application and now I want to deploy it as an installable program for any OS,
so I will need to use Qt Installer Framework,
and I will be using AppVeyor to compile and deploy this project.

I will try to explain in detail the whole process of starting from scratch with just a vague idea of what you want this program to do,
to writing it, testing it, and deploying it on GitHub using AppVeyor,
I have a somewhat working version of my application I called QtAppVeyor,
I tried to use as many concepts in one program, 
that it will be useful to know for any application you might work on,
so it uses Qt Settings to store variables, and SQL to store profiles,
this application was just an example application and could have done anything,
but I decided to make it build my AppVeyor Yaml Scripts it needs to deploy any application.

The reason I created this Repository is to document and create a project that can run on any OS, 
I will use Qt C++, Qt Installer Framework with an Updater built-in, 
so you will need to have a GitHub account,
and you can fork this project, or just create your own,
so what I want to do here, 
is cover most of what you need to know,
and at the same time, 
this is a learning experience for me to document it,
and learn how to do this myself,
I am a long way from deploying this application now,
mostly due to Cross-Platform issues with Windows and Mac,
and my lack of Scripting Knowledge for AppVeyor Scripts in Windows.

I will break each subject into a GitHub Wiki Page,
below is an Index.

1. [Virtual Machine](https://github.com/Light-Wizzard/QtAppVeyor/wiki/Virtual-Machine)
2. [Programing Style](https://github.com/Light-Wizzard/QtAppVeyor/wiki/Programing-Style)
3. [Cross Compile with MXE](https://github.com/Light-Wizzard/QtAppVeyor/wiki/Cross-Compile-with-MXE)

It will take me a while to get the Turioal done that explains how to use AppVeyor, 
I want to have a section that covers some of the commands, 
and tells you basically what it does and how it works,
without having to search the internet for issues you might encounter.

My name is Jeffrey Scott Flesher, I am a Medically Retired U.S. Air Force Helicopter Crew Cheif for Air Rescue and Special Operations, I was a Computer Test Station Technician on the (E)F-111 during the Gulf War, I was a Computer Programmer, and Electronic and Mechanical Engineer.
