# Django Built-in Testing Framework
## Overview
Django comes with a comprehensive built-in testing framework based on Python's unit-test module. It provides specialized tools for testing Django applications, including database support, request simulation, and Django-specific assertions.
## Key Features
### TestCase Classes:
* TestCase: Standard test case with database support

* SimpleTestCase: For tests that don't need a database

* TransactionTestCase: For testing database transactions

* LiveServerTestCase: For browser-based tests
### Test Client:
* Simulates GET/POST requests to your views

* Handles sessions and authentication

* Follows redirects
### Django-specific Assertions:
* assertContains()/assertNotContains()

* assertFormError()/assertFormValid()

* assertRedirects()

* assertTemplateUsed()
### Test Database:
* Automatic creation/destruction of test database

* Transaction rollback between tests

* Fixture loading support

### Small Code Example
from django.test import TestCase

from django.urls import reverse

class SimpleTest(TestCase):

    def test_homepage(self):

        response = self.client.get(reverse('home'))

        self.assertEqual(response.status_code, 200)

        self.assertContains(response, "Welcome")
