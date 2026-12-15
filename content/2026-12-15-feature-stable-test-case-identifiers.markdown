Title: Feature spotlight: Stable test identifiers with @TestCase
Headline: preserve execution history across human and AI-driven test automation
date: 2026-12-15 17:15
comments: true
og_image: images/features/testcase-decorator/banner.png
twitter_image: images/features/testcase-decorator/banner.png
tags: features

![Stable test suite identifiers](/images/features/testcase-decorator/banner.png "Stable test suite identifiers with @TestCase")

[Automation Frameworks plugins](https://kiwitcms.readthedocs.io/en/latest/plugins/automation-frameworks.html)
for Kiwi TCMS collect every result they see and record it as a `TestExecution`
inside the database! This needs a `TestCase` record as well.
Historically such a record was identified by its **summary** which for most
test automation frameworks is the function name or method name!
This convention works until:

- somebody renames a test, either through refactoring, moving files around and/or
  porting the entire test suite to a different framework
- AI test agents rewrite test function names, e.g. through agentic self-healing or
  updating assetions + names to match new behavior

Starting with **tcms-api 17.3** test suite authors can declare the identity
explicitly with the `@TestCase` decorator. The pytest and Django plugins have
been updated to pass the decorated test function through, so the decorator works
without any extra configuration.


## One decorator, stable identity

The decorator lives in `tcms_api.plugin_helpers` and attaches
[TestCase model](https://kiwitcms.readthedocs.io/en/latest/db.html#test-cases-model-diagram)
fields to a test function or test method:

```
from tcms_api.plugin_helpers import TestCase

@TestCase(id=45)
def test_coupon_guest():
    ...
```

The keyword arguments are ordinary `tcms.testcases.models.TestCase` fields.
In this example the plugin looks up TestCase with PK **45** and reports the
result against it, no matter what the test function is called. Rename
`test_coupon_guest` and the execution history stays on `TC-45`.


## How the lookup works

When a plugin calls `Backend.test_case_get_or_create()` with a decorated
callable, the fields attached by the decorator become the filter query:

- `@TestCase(id=45)` searches for `{"id": 45}`;
- `@TestCase(id=45, summary="...")` searches using both values;
- when no decorator is present, the old lookup by summary and current product
  is used, so existing plugins behave exactly as before.

A summary supplied by the decorator is authoritative and is used when a new
TestCase has to be created. It is never overwritten by the test function
doc-string. On creation the plugin fills in the usual defaults - category,
priority, case status, notes and `is_automated` - then forwards every decorator
field to `TestCase.create()`. The `id`/`pk` keys are lookup-only and are not
sent to the create API.

**Tip:** keep the lookup to immutable fields. `id` is the safest choice because
it never changes. Any field you add to the decorator, including `summary`,
becomes part of the identity - so changing that field later also changes which
record the plugin finds.


## Example with pytest

Install the updated plugin:

```shell
$ pip install --upgrade "kiwitcms-pytest-plugin>=17.3"
```

Then instrument your test suite like so:

```python
from tcms_api.plugin_helpers import TestCase

@TestCase(id=45)
def test_coupon_guest():
    assert apply_coupon("GUEST-10") == 10

@TestCase(id=46)
def test_coupon_guest_expired():
    assert not apply_coupon("GUEST-10", expired=True)
```

Run the suite the usual way:

```shell
$ TCMS_PRODUCT="My Product" TCMS_PRODUCT_VERSION="$(git rev-parse HEAD)" pytest -p tcms_pytest_plugin --kiwitcms
```

Tests without a decorator continue to be identified by their summary. The
plugin no longer overwrites an explicit `@TestCase(text=...)` or existing `TestCase.text`
values with the function doc-string. A doc-string value will be used only when
no `text=` is specified as a decorator field or the existing test case text in the database
is empty!


## Example with Django test runner

Install the updated plugin:

```shell
$ pip install --upgrade "kiwitcms-django-plugin>=17.3"
```


The Django test runner accepts the same decorator on test methods:

```
import unittest
from tcms_api.plugin_helpers import TestCase

class CouponTests(unittest.TestCase):
    @TestCase(id=45)
    def test_coupon_guest(self):
        self.assertEqual(apply_coupon("GUEST-10"), 10)
```

With `TEST_RUNNER = "tcms_django_plugin.TestRunner"` in `settings.py`, execute

```shell
./manage.py test
```

The decorated method is passed down from `startTest()` to `test_case_get_or_create()`
and resolves to the same TestCase every time.


Happy Testing!

---

If you like what we're doing and how Kiwi TCMS supports various communities
please help us!

- [Give ⭐ on GitHub](https://github.com/kiwitcms/kiwitcms/stargazers);
- [Join our newsletter](https://kiwitcms.us17.list-manage.com/subscribe?u=9b57a21155a3b7c655ae8f922&id=c970a37581)
  and follow all project news;
- [Become a subscriber](/#subscriptions) and help us sustain development
- [Become a reseller]({filename}pages/partners.html) and help us serve your community
