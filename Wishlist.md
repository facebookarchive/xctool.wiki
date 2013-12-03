This is more of a wish-list than a roadmap right now, but here are some things we'd love to have in xctool:

* [Annotations that control how tests are run.](Wishlist#annotations-that-control-how-tests-are-run)
* [Monitoring of infrastructure failures.](Wishlist#monitoring-of-infrastructure-failures)
* [Resume running partially completed test bundles.](Wishlist#resume-running-partially-completed-test-bundles)
* [Automatically identify flaky tests.](Wishlist#automatically-identify-flaky-tests)
* [Disabled test black-list.](Wishlist#disabled-test-black-list)
* [Enforced time-outs for tests.](Wishlist#enforced-time-outs-for-tests)
* [BDD-style output for the Kiwi + Specta test frameworks.](Wishlist#bdd-style-output-for-the-kiwi--specta-test-frameworks)
* [BDD-style output for the Kiwi + Specta test frameworks.](Wishlist#bdd-style-output-for-the-kiwi--specta-test-frameworks)
* [Make code-coverage work out-of-the-box with xctool.](Wishlist#make-code-coverage-work-out-of-the-box-with-xctool)

----

#### Annotations that control how tests are run.

  Sometimes we write tests that are only applicable to a certain iOS SDK version, or even a certain device type (e.g. the 3.5" vs 4" simulator).  There's currently no way to express these preferences or make the test runner handle these preferences.
  
  We'd like to be able to annotate our test code with extra attributes.  Before _xctool_ runs a test bundle, it would first query the test bundle to discover these preferences, then do the test run while honoring those preferences.  The querying already happens via _otest-query_ - we fetch a list of all test cases in the bundle - so now we need to extend this to dump extra attributes about each test.
  
  To start, we'd probably want attributes to control: SDK version, device type, timeout.
  
  How do we add annotations to Obj-C which doesn't have them?  I don't know.  Here's one idea, but maybe there's something better we can do.
  
  We could add a __TEST__ macro that looks like the following...
  
  ```objc
  TEST(testSomething, @{SDKS : @["6.0”, "7.0"],
                        DEVICES : @["iPhone Retina (4-inch)"],
                        TIMEOUT : 10.0,
                        })
  {
    XCTFail("This test fails!");
  }
  ```


  ... but expands to ...

  
  ```objc
  - (NSDictionary *)annotations_testSomething
  {
    // otest-query will call this method for each test case.
    return @{SDKS : @["6.0", "7.0"],
             DEVICES : @["iPhone Retina (4-inch)"],
             TIMEOUT : 10.0};
  }
  
  - (void)testSomething
  {
    XCTFail("This test fails!");
  }
  ```

  _otest-query_ will then be able to invoke this special annotations method to retrieve the attributes for a given test.  Then, instead of _otest-query_ returning just a JSON array of test names, it could return something like ...
  
  ```js
[
  {"name": "SomeTestClass/testSomething", "annotations": {"SDKS": ["6.0, "7.0"], "TIMEOUT": 10.0}},
  {"name": "SomeTestClass/testSomethingElse", "annotations": {}}
]
  ```

----

#### __Monitoring of infrastructure failures.__

  We need monitoring to help us identify problems in xctool across Facebook's and Travis-CI's build clusters.  For example, we've seen instances where the simulator will fail to launch for application tests, but we don't have any idea how wide spread the problem is.
  
  We should build a new xctool reporter that can log info about infrastructure failures (like the simulator failing to start).  It might also be interesting to log stats about build / test times in the aggregate.  Of course, it should be careful to not log anything specific to private projects.
  
  If we made it log to Parse, we could possible re-use it between FB and Travis-CI.

#### __Resume running partially completed test bundles__.

  Suppose you have a test bundle with 5 tests, and the 3rd test crashes.

  Today, we’d report something like …

  ```
SomeTest/testOne (passed or failed)
SomeTest/testTwo: (passed or failed)
SomeTest/testThree: (crashed while running)
SomeTest/testFour: (never ran, because testThree crashed)
SomeTest/testFive: (never ran, because testThree crashed)

  ```

  … but, that’s lame.  We should run this test bundle again, this time running only those final two tests that never ran.  We shouldn’t skip tests just because an earlier test crashed.

----

#### __Automatically identify flaky tests.__

  We occasionally get flaky tests.  They might be too timing dependent (e.g. quick timeouts).  They might be flaky when run concurrently with other tests (we’ve seen this with tests that use the same hard-coded temp file paths).  They might only pass or fail when run in a certain order (e.g. an earlier test might tickle some global state and not clean up after itself, and this might cause problems for later tests run in the same process).

  When tests fail, we should re-run them 1 or 2 times to see if it’s a constant failure.

  _flaky_ should also be a proper error state along with _passed_, _failed_, _errored_, etc.

----

#### __Disabled test black-list.__

  We’d like to have a better way to disable specific tests in our continuous integration runs.  Something like a black-list of specific tests to skip.

  At FB, we typically disable iOS tests by renaming the method to something like `DISABLED_testSomething`.  For us, this is better than unchecking a specific test in the Xcode scheme since we have many schemes / workspaces and we’d have to update them all.  And, it’s better than commenting out the code since it’d be more likely to rot that way.  The downside is this requires a commit.

  We should add an option to the __run-tests__ command that reads in a text file of test cases to skip.  Once we have this, we can integrate it with FB’s web-based, database-backed tool that lets quickly enable/disable tests.

----

#### __Enforced time-outs for tests.__

  If a test decides to dead-lock, xctool will appear to hang indefinitely.  We should add some soft of watch-dog that will kill hung tests.  We see this occasionally at Facebook in our iOS tests.  It's especially frustrating because it looks like a bug in xctool at first, but really it's a bug in the test code.

----
  
#### __BDD-style output for the Kiwi + Specta test frameworks.__

  Right now, Kiwi test output looks like …

  ```
run-test KiwiTests-XCTest.xctest (iphonesimulator7.0, logic-test, GC OFF)
      -[KiwiTests_XCTest Foo_ItDoesSomething]
    ✓ -[KiwiTests_XCTest Foo_ItDoesSomething] (3 ms)
      -[KiwiTests_XCTest Foo_ItDoesAnotherthing]
    ✓ -[KiwiTests_XCTest Foo_ItDoesAnotherthing] (0 ms)
  ```

  It’d be awesome if it could instead look like …

  ```
run-test KiwiTests-XCTest.xctest (iphonesimulator7.0, logic-test, GC OFF)

      Foo
        does something ✓ (3 ms)
        does another thing ✓ (0 ms)      
  ```

  Kiwi knows the full-text description for the _describe_ and _it_ blocks, but we’re not currently capturing that inside of _otest-shim_.  The BDD community would probably love this.

----

#### __Make code-coverage work out-of-the-box with xctool.__

  It seems pretty hard to setup iOS testing with code coverage:

  * <https://www.cocoanetics.com/2013/10/xcode-coverage/>
  * <http://www.bubblefoundry.com/blog/2013/09/generating-ios-code-coverage-reports/>

  Could we make testing with code-coverage work out-of-the-box with xctool?  It’d be great if the __run-tests__ action could automatically output HTML code coverage results without requiring any code or project modifications.