# About

Hello everyone I'm Nerya, 
And I build some simple Class for work with JSON Data Storage NoSQL,
We can change JSON Files on our server simply.

# So What we can do?
1. Get
2. Add
3. Update
4. Remove
    
    
## Get
    <?php
          // We get the DBJsonCon.php file 
          $docRoot = $_SERVER['DOCUMENT_ROOT'];
          $DBJsonCon = $docRoot . '/config/DBJsonCon.php';
          require_once $DBJsonCon;
          // Select By Column
          //  $QGet = $DBJ->getLine(Value,Column,Group);

          $QGet = $DBJ->getLine("email@ex.com","Email","Customers");
          if($QGet != 0){
              print_r($QGet);
          } 
    ?>


## Add
    <?php
              // We get the DBJsonCon.php file 
              $docRoot = $_SERVER['DOCUMENT_ROOT'];
              $DBJsonCon = $docRoot . '/config/DBJsonCon.php';
              require_once $DBJsonCon;

              // Insert Query 
              $q = $DBJ->addLine('
                      {
                          "Name" : "Edi Cohen",
                          "Email": "ediedi@ex.com",
                          "City" : "Tel Aviv"
                      }
              ',"Customers");
              echo $q;
    ?>
    
 ## Update
     <?php
        // We get the DBJsonCon.php file 
        $docRoot = $_SERVER['DOCUMENT_ROOT'];
        $DBJsonCon = $docRoot . '/config/DBJsonCon.php';
        require_once $DBJsonCon;

        // Update By Column
        //  $QUpdate = $DBJ->update(Value,Column,NewValue,Group);
        $QUpdate = $DBJ->update("email@ex.com","Email","newemail@ex.com","Customers");
        echo $QUpdate; 
    ?>    
 ## Remove
    <?php
        // We get the DBJsonCon.php file 
        $docRoot = $_SERVER['DOCUMENT_ROOT'];
        $DBJsonCon = $docRoot . '/config/DBJsonCon.php';
        require_once $DBJsonCon;

        // Delete By Column
        //  $QRemove = $DBJ->removeLine(Value,Column,Group);
        $QRemove = $DBJ->removeLine("email@ex.com","Email","Customers");
        echo $QRemove;
    ?>
