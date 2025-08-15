#### SKIPPING A TEST

````cpp fold title:Skipping_a_test
class TestLambdaTest:
    def test_sample_app_title(self):
        driver = webdriver.Chrome()
        driver.get("https://lambdatest.github.io/sample-todo-app/")
        pytest.skip() 
        expected_title = "Sample page - lambdatest.com"
        assert expected_title == driver.title

````

````cpp fold title:Skipping_a_mark
@pytest.mark.skip(reason="Code has not been deployed")
    def test_ecommerce_title(self):
        driver = webdriver.Chrome()
        driver.get("https://ecommerce-playground.lambdatest.io/index.php?route=product/category&path=17")
        expected_title = "Software"
        assert expected_title == driver.title
````

````cpp title:Skipping_a_mark_unconditional_skip
@pytest.mark.skip()
    def test_special_offers(self):
        driver = webdriver.Chrome()
        driver.get("https://ecommerce-playground.lambdatest.io/index.php?route=product/special")
        expected_title = "Special Offers"
        assert expected_title == driver.title
````

````cpp title:Terminal
SKIPPED [1] test_skip.py:9: Skipped
SKIPPED [1] test_skip.py:13: Code has not been deployed
SKIPPED [1] test_skip.py:20: unconditional skip
````

_________________________________________________________

#### SKIP IF CONDITION

````cpp title:Test_is_not_skipped
 @pytest.mark.skipif(datetime.now() >= datetime(2099, 12, 31),reason="Repo is not complete")

    def test_pytest_github_repo(self):
        driver = webdriver.Chrome()
        driver.get("https://github.com/RexJonesII/PytestTutorials")
        expected_title = "RexJonesII"
        print("Title: ", expected_title)
        assert driver.title.__contains__(expected_title)
````

````cpp
PASSED test_skip.py::TestLambdaTest::test_pytest_github_repo
SKIPPED [1] test_skip.py:10: Skipped
SKIPPED [1] test_skip.py:14: Code has not been deployed
SKIPPED [1] test_skip.py:21: unconditional skip
````

````cpp title:Test_is_skipped
@pytest.mark.skipif(datetime.now() <= datetime(2099, 12, 31),reason="Repo is not complete")

    def test_pytest_github_repo(self):

        driver = webdriver.Chrome()

        driver.get("https://github.com/RexJonesII/PytestTutorials")

        expected_title = "RexJonesII"

        print("Title: ", expected_title)

        assert driver.title.__contains__(expected_title)
````

````cpp
SKIPPED [1] test_skip.py:10: Skipped
SKIPPED [1] test_skip.py:14: Code has not been deployed
SKIPPED [1] test_skip.py:21: unconditional skip
SKIPPED [1] test_skip.py:28: Repo is not complete
````

___________________________________________

#### TEST FAIL

````cpp title:Failed_test
import pytest  

class Test_Math:
    def test_divide_number(self):
        pytest.xfail("Need to investigate")
        num = 10
        result = num + num
        assert result == num / num
````

````cpp title:Terminal
test_fail.py::Test_Math::test_divide_number XFAIL (Need to investigate)
XFAIL test_fail.py::Test_Math::test_divide_number - Need to investigate
````

_______________________________________________________________

````cpp title:Failed_mark
import pytest  

class Test_Math:
    def test_divide_number(self):
        pytest.xfail("Need to investigate")
        num = 10
        result = num + num
        assert result == num / num  

    @pytest.mark.xfail(reason="Result Add Numbers & Not Multiply")
    def test_square_number(self):
        num = 10
        result = num + num
        assert result == num ** 2

````

````cpp title:Terminal
test_fail.py::Test_Math::test_square_number XFAIL (Result Add Numbers & Not Multiply)
XFAIL test_fail.py::Test_Math::test_square_number - Result Add Numbers & Not Multiply
````

________________________________________________________

````cpp title:Correct_test_with_failed_mark
@pytest.mark.xfail(reason="Result & Assert Are Correct")
    def test_cube_number(self):
        num = 10
        result = num * num * num
        assert result == num ** 3
````

````cpp title:Terminal
test_fail.py::Test_Math::test_cube_number XPASS (Result & Assert Are Correct) 
XPASS test_fail.py::Test_Math::test_cube_number - Result & Assert Are Correct

===== 2 xfailed, 1 xpassed in 0.11s =======
````

________________________________________

#### STOP TEST

````cpp title:Stop_command
pytest test_stop.py --maxfail=1
````

````cpp
PASSED test_stop.py::Test_Math::test_number_square
FAILED test_stop.py::Test_Math::test_divide_number - assert 20 == (10 / 10)
!!!!!!!!!!!!!!!!!!!! stopping after 1 failures !!!!!!!!!!!!!!!!
=========== 1 failed, 1 passed in 0.14s =====
````

