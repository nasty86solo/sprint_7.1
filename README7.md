Тестирование API сервиса Яндекс.Самокат
In conftest.py:

> @@ -0,0 +1,26 @@
+
+import pytest, allure
+from utils.api import post, delete
+from utils.generator import courier as build_courier
+
+@pytest.fixture(scope="function")
+def courier():
+    data = build_courier()
+    with allure.step("Создаём курьера"):
+        r = post("/courier", data=data)
Можно лучше: можно вынести вызовы апи методов в отельные классы. И объединять их по сущности. Такая реализация позволит удобно переиспользовать эти методы. (Например, можно разделить на классы Курьер и Заказ)

In conftest.py:

> @@ -0,0 +1,26 @@
+
+import pytest, allure
+from utils.api import post, delete
+from utils.generator import courier as build_courier
+
+@pytest.fixture(scope="function")
+def courier():
+    data = build_courier()
+    with allure.step("Создаём курьера"):
+        r = post("/courier", data=data)
+        assert r.status_code in (201, 409), f"unexpected status {r.status_code}: {r.text}"
Можно лучше: проверки в фикстурах избыточны. Они должны производиться в рамках тестовых методов

In tests/test_courier_create.py:

> +import pytest, allure
+from utils.api import post
+from utils.generator import courier as gen_courier
+
+@allure.feature("Courier")
+@allure.story("Create courier")
+class TestCourierCreate:
+    def test_courier_can_be_created(self):
+        body = gen_courier()
+        r = post("/courier", data=body)
+        assert r.status_code == 201
+        assert r.json().get("ok") is True
+
+    def test_cannot_create_same_twice(self):
+        body = gen_courier(login="same_login")
+        assert post("/courier", data=body).status_code in (201, 409)
Нужно исправить: здесь и далее: проверки лишь статуса кода недостаточно. Необходимо также парсить ответ.

In tests/test_courier_create.py:

> @@ -0,0 +1,26 @@
+
+import pytest, allure
+from utils.api import post
+from utils.generator import courier as gen_courier
+
+@allure.feature("Courier")
+@allure.story("Create courier")
+class TestCourierCreate:
+    def test_courier_can_be_created(self):
Нужно исправить: здесь и далее: для читаемого отображения отчетов над каждым тестовым методом необходимо ставить декоратор title.

In tests/test_orders_list.py:

> @@ -0,0 +1,12 @@
+
+import allure
+from utils.api import get
+
+@allure.feature("Orders")
+@allure.story("List")
+class TestOrdersList:
+    def test_list_contains_orders(self):
+        r = get("/orders")
+        assert r.status_code == 200
+        body = r.json()
+        assert isinstance(body.get("orders"), list) if isinstance(body, dict) else isinstance(body, list)
Нужно исправить: if, else в тестовых сценариях недопустимы, т.к. условия предполагают разные варианты исхода. А значит это должны быть два отдельных тестовых сценария

In utils/api.py:

> @@ -0,0 +1,13 @@
+
+import requests
+
+BASE = "https://qa-scooter.praktikum-services.ru/api/v1"
+
+def post(path, *, json=None, data=None, params=None):
Нужно исправить: здесь и далее: отсутствует декоратор step над методом. Его необходимо прописывать над методами для информативного allure отчета.
