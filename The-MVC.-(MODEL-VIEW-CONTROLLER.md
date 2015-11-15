#WHAT IS MVC?
Copypasting from wikipedia , Model–view–controller (MVC) is a software architectural pattern for implementing user interfaces. It divides a given software application into three interconnected parts, so as to separate internal representations of information from the ways that information is presented to or accepted from the user.

Traditionally used for desktop graphical user interfaces, this architecture has become extremely popular for designing web applications.

If you are not familiar with using a MVC you might need to google up a bit, but in short, MVC tries to keep the Controller code (where you'll load data from a database, or make mathematical calculations or check for session permissions) from the view (or GUI) code (where you'll print all of the information and HTML)

Head to modules/main/maincontroller.php

    class main extends ViewHelper
    {
	
	public function mainController()
	{
		//This loads the main page
		$this->generate();
	}
	
    }

the mainController Function will be the one called by default when you run your app (www.yourwebsite.com, or localhost/yourproject or whatever) . Here is where you will place your controller. Each module can have a handler associated to it. The handler will be stored in the handlers folder, and will be loaded automatically if the app uses the main controller. If you need the controller to print something (which normally you'll probably need to) simply call the generate() method. 

Each php controller has a JS associated controller too. That way each module has separated it's own JS code and it's own HTML code and it's own PHP code so that it's easier to find and easier to maintain in the future.

If you look at the JS folder, you can also find there a mainController.js file as well as a common folder. This common folder will be loaded automatically when the module is loaded no matter what controller will be used. Controller specific code is loaded in each of the xxxController.js files. We'll talk about that in our next chapter. 