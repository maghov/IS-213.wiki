## Getting started with tests
Testing is an important feature that we encourage people to help us out with. In order to get started with testing your features, here is a simple instruction on how to set up a Unit Test on Xcode. 

1. The first step is to go to targets, and clicking on the + sign at the bottom left corner. 
![alt text](http://i.imgur.com/dbT1u1N.png)
2. Afterwards you must choose the Unit Test option, type in your credentials and click next.
![alt text](http://i.imgur.com/nPceaND.png)
3. You will then see a new target that has been created, which in our example, is called the "LoginV1Tests" target
4. Afterwards, you must click on "All" and "Combined" options, shown as the blue squares in the image below, and scroll down until you find the Build Options section - in here you must change the value to "Yes" on the "Enable Testability" option
![alt text](http://i.imgur.com/3H06Fd2.png)
5. This generates a new folder, with a new swift file, in here you may write the necessary functions to carry out the tests that you wish. 
![alt text](http://i.imgur.com/HNAvxOq.png)

After the folder is generated you will see your new test file, which in our case is called the, "LoginV1Tests.swift". In here you will find generated example functions

```
import XCTest

class LoginV1Tests: XCTestCase {
    
    override func setUp() {
        super.setUp()
        // Put setup code here. This method is called before the invocation of each test method in the class.
    }
    
    override func tearDown() {
        // Put teardown code here. This method is called after the invocation of each test method in the class.
        super.tearDown()
    }
    
    func testExample() {
        // This is an example of a functional test case.
        // Use XCTAssert and related functions to verify your tests produce the correct results.
    }
    
    func testPerformanceExample() {
        // This is an example of a performance test case.
        self.measure {
            // Put the code you want to measure the time of here.
        }
    }
    
}
```

We require help with implementing functions to help us carry out different types of unit tests.  