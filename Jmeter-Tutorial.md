Step by Step Tutorial for Jmeter

1. Go and download the Jmeter from respective website, its a open source testing software. its used for performace testing and its web application testing software.

2. Go to terminal

  2.1 Assign the bin path
      Ex : cd apache-jmeter-4.0/bin
  2.2 use comment for sh jmeter.sh
      Ex : Home : $ sh jmeter.sh
      (before run this program comfirm apache Jmeter.jar available in bin path)

3. Test plan

   3.1 Create Thread Group
       Ex : Test plan (Right click)--> Add --> Thread (User)--> Thread Group
   3.2 Thread Group

      3.2.1 Add Http Request 
            Ex : Thread Group(Right Click) --> Add --> Sampler --> HTTP Request
          3.2.1.1 HTTP Request Settings
                  1. protocol [http] = Value("http")
                  2. Server Name or IP = Value ("Website address")
                  3. Method select "POST"
                  4. Path Denote by after the actual url for the respective website
                  5. If you need to add password and username below parameter request.(optional)"When testing login page
   
      3.2.2 Add View Result Tree

           1. Thread GRoup --> Add -- Listener --> View Result tree

 

  
Run IT..!