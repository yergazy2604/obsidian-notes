
### Просмотр маркеров 

`pytest --markers`

##### Пример кода

`@pytest.mark.smoke`  
`def test_lambdatest_ajax_form():`  
    `driver = webdriver.Chrome()`  
    `driver.maximize_window()`  
    `driver.get("https://www.lambdatest.com/selenium-playground/ajax-form-submit-demo")`  
    `driver.find_element(By.ID, "title").send_keys("Pytest Tutorial")`  
    `driver.find_element(By.ID, "description").send_keys("Pytest Tutorial Description")`  
    `driver.find_element(By.ID, "btn-submit").click()`  
    `request = driver.find_element(By.ID, "submit-control").text`  
    `assert request.__contains__("Processing")`  
  
`def test_e2e():`  
    `print("End To End Test")`  
  
`@pytest.mark.smoke`  
`def test_login():`  
    `print("Login to Application")`  
  
`@pytest.mark.smoke`  
`def test_logout():`  
    `print("Logout Application")`

##### Команда запуска: 

`pytest -m "smoke" -rA -v`

тест запускается с  `PytestUnknownMarkWarning: Unknown pytest.mark.smoke - is this a typo?`

запуск без warnings

`pytest -m "smoke" -rA -v --disable-warnings`


##### Использование нескольких маркеров

`@pytest.mark.integration`  
`@pytest.mark.smoke`  
`def test_lambdatest_ajax_form():`  
    `driver = webdriver.Chrome()`  
    `driver.maximize_window()`  
    `driver.get("https://www.lambdatest.com/selenium-playground/ajax-form-submit-demo")`  
    `driver.find_element(By.ID, "title").send_keys("Pytest Tutorial")`  
    `driver.find_element(By.ID, "description").send_keys("Pytest Tutorial Description")`  
    `driver.find_element(By.ID, "btn-submit").click()`  
    `request = driver.find_element(By.ID, "submit-control").text`  
    `assert request.__contains__("Processing")`

 `pytest -m "smoke and integration"`

`pytest -m "smoke and not integration"`

`pytest -m "smoke or integration"`



___________________________________________________________________________

`import pytest`  
`from selenium import webdriver`  
`from selenium.webdriver.common.by import By`  
  
`pytestmark = pytest.mark.regression`  // определение маркера глобально для всех методов в файле
  
  
`@pytest.mark.integration`  
`@pytest.mark.smoke`  
`def test_lambdatest_ajax_form():`  
    `driver = webdriver.Chrome()`  
    `driver.maximize_window()`  
    `driver.get("https://www.lambdatest.com/selenium-playground/ajax-form-submit-demo")`  
    `driver.find_element(By.ID, "title").send_keys("Pytest Tutorial")`  
    `driver.find_element(By.ID, "description").send_keys("Pytest Tutorial Description")`  
    `driver.find_element(By.ID, "btn-submit").click()`  
    `request = driver.find_element(By.ID, "submit-control").text`  
    `assert request.__contains__("Processing")`  
  
`def test_e2e():`  
    `print("End To End Test")`  
  
`@pytest.mark.smoke`  
`def test_login():`  
    `print("Login to Application")`  
  
`@pytest.mark.smoke`  
`def test_logout():`  
    `print("Logout Application")`

команда запуска  `pytest -m "regression"`

____________________________________________________

назначение нескольких маркеров

`pytestmark = [pytest.mark.regression, pytest.mark.sanity]`

 `pytest -m "regression or sanity"`

Запуск всех маркеров 

`pytest --markers`

