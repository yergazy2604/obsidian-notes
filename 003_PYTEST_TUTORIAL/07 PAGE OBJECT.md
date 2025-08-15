#### BASE PAGE

````cpp title:Base_page_settings
from selenium import webdriver
from selenium.webdriver.common.by import By  

class BasePage:
    # The purpose of aBase Page is to contain methods to all page objects
    def __init__(self, driver):
        self.driver = driver  

    def find(self, *locator):
        return self.driver.find_element(*locator)

    def click(self, locator):
        self.find(*locator).click()
        self.driver.find_element(*locator).click()  

    def set(self, locator, value):
        self.find(*locator).clear()
        self.find(*locator).send_keys(value)  

    def get_text(self, locator):
        return self.find(*locator).text

    def get_title(self):
        return self.driver.title

    def click_right_menu_page(self, page_name):
        #self.click(self.page(page_name))
        page = By.XPATH, "//aside[@id='column-right']//a[text()=' "+ page_name +"']"
        self.click(page)  

    #This method allows us to click page, check if page is visible
    def page(self, page_name):
        return By.XPATH, "//aside[@id='column-right']//a[text()=' "+ page_name +"']"
````

_______________________________
#### TEST DATA

````cpp title:utilities/test_data.py
class TestData:
    url =          "https://ecommerce-playground.lambdatest.io/index.php?route=account/login"
    email =        "yergazy.nur@yandex.kz"
    password =     "Qwerty123"
````

#### STORE LOCATORS

````cpp title:utilities/locators.py
from selenium.webdriver.common.by import By  

class ChangePasswordLocators:
    password = (By.ID, "input-password")
    confirm_password = (By.ID, "input-confirm")
    continue_button = (By.XPATH, "//div[@id='content']//input[@value='Continue']")
    error_message = (By.CSS_SELECTOR, "#content .text-danger")
````

#### TESTS

````cpp title:Login_page_test_setup
from pages.base_page import BasePage
from selenium.webdriver.common.by import By
from pages.my_account_page import MyAccountPage  

class LoginPage(BasePage):
    email_address_field = (By.ID, "input-email")
    password_field = (By.ID, "input-password")
    login_button = (By.XPATH, "//input[@value='Login']")
    warning_message = (By.CSS_SELECTOR, "#account-login .alert-danger")  

    def __init__(self, driver):
        super().__init__(driver)  

    def set_email_address(self, email_address):
        self.set(self.email_address_field, email_address)  

    def set_password(self, password):
        self.set(self.password_field, password)  

    def click_login(self):
        self.click(self.login_button)
        return MyAccountPage(self.driver)  

    def get_warning_message(self):
        return self.get_text(self.warning_message)
        
    def log_into_application(self, email, password):
        self.set_email_address(email)
        self.set_password(password)
        self.click_login()
````

````cpp title:Logn_page_test_implementation
import pytest
from pages.login_page import LoginPage
from tests.base_test import BaseTest
from utilities.test_data import TestData  

class TestLogin(BaseTest):  

    def test_valid_credentials(self):
        login_page = LoginPage(self.driver)
        login_page.set_email_address(TestData.email)
        login_page.set_password(TestData.password)
        login_page.click_login()
        actual_title = login_page.get_title()
        assert actual_title == "My Account"  

    def test_invalid_credentials(self):
        login_page = LoginPage(self.driver)
        login_page.log_into_application("Invalid Email", "Invalid Pass")
        actual_message = login_page.get_warning_message()
        assert actual_message.__contains__("Warning")
````

