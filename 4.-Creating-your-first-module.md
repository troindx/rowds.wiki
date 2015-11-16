Head to the modules folder and create a new folder . For demonstration purposes we are going to call this folder "test". Create the file testController.php inside. Open it and edit it

    class test extends ViewHelper
    {
     public function mainController()
     {
      $view->testinfo = "HelloWorld"
      $this->generate()
     }
    }

this module will be the one loaded when the website uses the test module we just created. (www.yourwebsite.com/test) It will be called test because the folder is called test. The controller loaded by default in each module is also called main. The modules that are loaded by default can be altered in the defines.php file stored in the essential folder.

By definition, the way you call your modules and controllers in ROWDS is simply YOURURL/module/controller . If no module is specified, the main module (or the module defined by the MODULE_DEFAULT define in the defines.php file) will be loaded. If no controller is specified, the main action will be loaded ( or the action defined by the ACTION_DEFAULT define in the defines.php file). For instance YOURURL/clients/getClientList will load the getClientList controller from the clients module. YOURURL/clients will load the main controller from the clients module.

To pass variables, simply add them after the controller in this way. YOURURL/clients/getClientlist/variable/value/variable2/value2/variable3/value3... and so on. These variables can be accesed through the $_GET array as you'd normally do with any url variable.

Any information you need to pass to the view you can store it in the $view object. the $view object is a standardclass object where you can store any information or other objects in order for them to appear on the view. In this case we are storing a simple string, but in your app specific this could be anything, from strings, to numbers, calculations, database arrays or objects.

The generate() method will load the view associated to this controller. If no argument is specified, ROWDS will load the file associated to the controller. By default, each controller has an associated view in the views folder. Hence, the mainController will load mainView.php. The getClientsController() will load the getClientsView.php file, the loadMagicUnicornController() will load the loadMagicUnicornView.php and so on. If you want to change the view to something else (because for instance, your controller will have different views depending on a given variable) just pass the name of the view to the generate method, and that will be the file ROWDS loads (for instance, `$this->generate('tacos')` will load the tacos.php file inside the views folder) 

Create a new folder inside the test folder we created before and name it "views". Once inside, create the file "mainview.php". Here is where your HTML code will start. Copy paste the following

`<div class="testInfo"><?php echo $view->testinfo; ?></div>`

This is pretty straight forward right? That's how you work.

##Creating a HANDLER

Lets imagine our app needs a Handler to act as a middleware. Create a folder and name it "handlers", Once there, create a file and name it "DatabaseHandler.php". You can call this however you like. All files in the Handlers folder will be loaded. For demonstration purposes, in our case we are gonna set up a basic handler that only has a function to add up numbers, but here you'd normally load data from a database like MYSQL or MONGODB. We will cover this later.

    <?php
    Class DatabaseHandler
    {
     public function addTwoNumbers($a, $b)
    {
      return $a + $b;
    }

    }
?>

heading back to the testController.php. Since the DatabaseHandler is inside the handlers file. You can instance new classes of it.

    class test extends ViewHelper
    {
     public function mainController()
     {
      $DBH = new DatabaseHandler();
      $this->view->numbers = $DBH->addTwoNumbers($_GET['a'],$_GET['b']);
      $this->generate()
     }
    }

Our view (views/testView.php) will now print the result.

     <div class="test"><?php echo $view->numbers;?></div>

Extremely straight forward, right? :-D

***

If (for some weird reason) you do not wish to use SEO or SEF URL, the URL variables for ROWDS are  ?option=moduleName&action=actionName

