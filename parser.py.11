from tkinter import Button, Label, ttk, Frame, messagebox, StringVar, filedialog, Entry, END
from selenium.webdriver.common.keys import Keys  # Import Keys for ENTER key
from itertools import product
import pandas as pd
from selenium import webdriver
from selenium.webdriver.common.by import By
import time
import os
import random
import sys
import re
import threading
import tkinter as tk
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.common.exceptions import (
    WebDriverException,
    NoSuchElementException,
    StaleElementReferenceException,
    TimeoutException,
)
from datetime import datetime
from selenium.webdriver import ActionChains
from selenium.webdriver.firefox.service import Service
from selenium.webdriver.firefox.options import Options
import gc


# Создание главного окна
window = tk.Tk()
window.title("LinkedIn Profile Parser")
window.geometry('1500x900')
window.configure(bg="#F0F4F8")
# Создание переменной для статуса
status_var = tk.StringVar()

# для парсинга
data_list = []
unique_links = set()
count_company = set()
parsing_active = False
status_var = StringVar()
parsed_count_var = StringVar(value="Количество спарсенных профилей: 0, компаний: 0")  # Для отображения количества спарсенных профилей

# Сначала создаем глобальные переменные для хранения данных
loaded_company_data = None
loaded_location_data = None
loaded_title_data = None
loaded_domain_data = None
loaded_keywords_data = None

#counter page
page_counter = 0
driver = None

# Событие для управления потоками
control_event = threading.Event()
control_event.set()  # По умолчанию потоки могут работать
pause_flag = False  # Изначально пауза выключена
# Функция для мониторинга кнопки



def monitor_requests():
    global filter_thread
    control_event.wait()

    while True:
        control_event.wait()
        try:
            # Используем более гибкое ожидание
            try:
                h3_element = WebDriverWait(driver, 5).until(EC.presence_of_element_located((By.XPATH, "/html/body/main/div[1]/div[2]/div[2]/h3")))
            except TimeoutException:
                h3_element = None  # Если элемента нет, продолжаем цикл

            try:
                many_request_btns = driver.find_elements(By.XPATH, "/html/body/div[10]/section/div/div/button/li-icon")
                captcha = driver.find_elements(By.XPATH, "/html/body/div[2]/div[4]/div/div/button")
            except TimeoutException:
                pass

            if h3_element and h3_element.text == "Too Many Requests":
                status_var.set("Button detected: pausing all threads... for 2 hours")
                save_to_csv_auto()
                control_event.clear()  # Останавливаем другие потоки
                time.sleep(7200)  # Ждем 2 часа
                driver.execute_script("location.reload()")
                time.sleep(10)
                status_var.set("Возобновление работы")
                control_event.set()  # Возобновляем потоки

            if not filter_thread.is_alive():
                status_var.set("Поток фильтрации потерян, переработка...")
                save_to_csv_auto()
                driver.get("https://www.linkedin.com/sales/search/people?viewAllFilters=true")

                time.sleep(10)
                # Запуск нового потока фильтрации
                filter_thread = threading.Thread(target=start_filter)
                filter_thread.start()
                time.sleep(15)
                status_var.set("Возобновление работы")
                control_event.set()  # Возобновляем потоки

            elif many_request_btns:
                status_var.set("Button detected: pausing all threads... for 1 hour")
                save_to_csv_auto()
                control_event.clear()  # Останавливаем другие потоки
                time.sleep(3600)  # Ждем 1 час
                driver.execute_script("location.reload()")
                time.sleep(10)
                status_var.set("Возобновление работы")
                control_event.set()  # Возобновляем потоки

            elif captcha:
                control_event.clear()
                save_to_csv_auto()
                captcha.click()
                control_event.set()  # Возобновляем потоки
            else:
                print("Button not active. Threads continue to run.")

        except StaleElementReferenceException:
            print("Stale element reference detected. Retrying...")
            save_to_csv_auto()
            time.sleep(2)  # Ждем немного, чтобы страница обновилась
            continue  # Переходим к следующей итерации и ищем элемент заново

        except NoSuchElementException:
            print("Button not found. Threads continue to run.")

        time.sleep(5)  # Проверяем каждые 5 секунд


# Определяем путь к geckodriver
if getattr(sys, 'frozen', False):
    # Если скрипт запущен как .exe
    current_directory = os.path.dirname(sys.executable)
else:
    # Если скрипт запущен как обычный Python файл
    current_directory = os.path.dirname(os.path.abspath(__file__))

# Путь к geckodriver
geckodriver_path = os.path.join(current_directory, 'driver', 'geckodriver.exe')

# Путь к Firefox (укажите путь, если он не установлен в стандартном месте)
firefox_binary_path = r"C:\Program Files\Mozilla Firefox\firefox.exe"  # Путь к Firefox на вашем ПК

# Проверяем наличие geckodriver
if not os.path.exists(geckodriver_path):
    print(f"Ошибка! geckodriver не найден по пути: {geckodriver_path}")
    sys.exit(1)  # Прерываем выполнение, если geckodriver не найден

print(f"Путь к geckodriver: {geckodriver_path}")

# Функция для инициализации драйвера
def init_driver():
    global driver
    # Создаём объект Service для geckodriver
    service = Service(geckodriver_path)
    
    # Настраиваем FirefoxOptions
    firefox_options = Options()
    
    # Указываем путь к бинарному файлу Firefox
    firefox_options.binary_location = firefox_binary_path
    
    # Настройки для повышения производительности и стабилизации
    firefox_options.add_argument("--disable-dev-shm-usage")
    firefox_options.add_argument("--no-sandbox")
    firefox_options.add_argument("--disable-gpu")
    firefox_options.add_argument("--disable-extensions")
    firefox_options.add_argument("--disable-popup-blocking")
    firefox_options.add_argument("--start-maximized")
    firefox_options.add_argument("--disable-infobars")
    firefox_options.add_argument("--incognito")
    firefox_options.add_argument("--disable-features=NetworkService,NetworkServiceInProcess")
    firefox_options.add_argument("--disable-usb-keyboard-detect")
    firefox_options.add_argument("--disable-webgl")
    firefox_options.add_argument("--disable-webrtc")
    firefox_options.add_argument("--disable-software-rasterizer")
    firefox_options.add_argument("--blink-settings=imagesEnabled=false")  # Отключение изображений

    # Отключение изображений для повышения скорости
    firefox_options.set_preference("permissions.default.image", 2)  # Отключение изображений
    firefox_options.set_preference("dom.ipc.plugins.enabled.libflashplayer.so", False)  # Отключение Flash
    
    # Инициализация драйвера
    driver = webdriver.Firefox(service=service, options=firefox_options)

    # Устанавливаем тайм-аут на загрузку страницы
    driver.set_page_load_timeout(500)  # Установите нужное значение в секундах

# Запуск драйвера
init_driver()

def clear_browser_data_except_cookies():
    # Очистка локального и сессионного хранилища
    driver.execute_script("window.localStorage.clear();")
    driver.execute_script("window.sessionStorage.clear();")

def open_browser():
    global driver
    try:
        # Проверка на существование активного окна
        if driver is None or driver.session_id is None or len(driver.window_handles) == 0:
            if driver is not None:
                print("Драйвер был закрыт, перезапускаем.")
                driver.quit()  # Закрываем старый драйвер, если он был открыт
            init_driver()  # Перезапускаем драйвер
            print("Открываем новый браузер.")
        else:
            print("Браузер уже открыт, используем существующее окно.")
        driver.get("https://www.linkedin.com/sales/search/people?viewAllFilters=true")
    except WebDriverException as e:
        print(f"Ошибка с WebDriver: {e}")
        driver = None  # Обнуляем драйвер в случае ошибки
        init_driver()  # Перезапускаем драйвер
        print("Открываем новый браузер.")
        driver.get("https://www.linkedin.com/sales/search/people?viewAllFilters=true")


def random_wait(min_time, max_time):
    control_event.wait()
    time.sleep(random.uniform(min_time, max_time))


def slow_scroll():
    control_event.wait()
    status_var.set("Скроллинг страницы")

    time.sleep(5)  # Небольшая пауза перед началом скроллинга
    last_elements_count = 0  # Переменная для отслеживания изменений в количестве элементов
    i = 0

    while True:
        control_event.wait()
        # Обновляем список элементов при каждом шаге
        elements = driver.find_elements(By.XPATH, '//*[@id="search-results-container"]/div/ol/li')

        # Если новых элементов не появилось, завершаем цикл
        if len(elements) == last_elements_count:
            break

        # Обновляем счетчик элементов для следующей проверки
        last_elements_count = len(elements)

        # Прокручиваем и обрабатываем все элементы по очереди
        while i < len(elements):
            control_event.wait()
            # Вызываем функцию парсинга для текущего элемента
            parse_profile(i)


            element = elements[i]
            try:
                actions = ActionChains(driver)
                actions.move_to_element(element).perform()
            except:
                driver.execute_script("arguments[0].scrollIntoView({behavior: 'smooth', block: 'center'});", element)


            # Увеличиваем индекс для следующего элемента
            i += 1

            # Добавляем случайную паузу во время скроллинга
            if random.random() < 0.2:  # 20% шанс на паузу
                random_wait(3, 13)  # Пауза от 3 до 13 секунд
            time.sleep(random.uniform(0.5, 4))  # Медленный скроллинг

    driver.execute_script("window.scrollBy(0, 1000);")


def parse_profile(i):
    control_event.wait()
    status_var.set("Cобираем профайл")
    
    if not parsing_active:
        return
    
    try:
        name_xpath = f'//*[@id="search-results-container"]/div/ol/li[{i + 1}]/div/div/div[2]/div[1]/div[1]/div/div[2]/div[1]/div[1]/a/span'
        company_xpath = f'//*[@id="search-results-container"]/div/ol/li[{i + 1}]/div/div/div[2]/div[1]/div[1]/div/div[2]/div[2]/a'
        position_xpath = f'//*[@id="search-results-container"]/div/ol/li[{i + 1}]/div/div/div[2]/div[1]/div[1]/div/div[2]/div[2]/span[1]'
        geo_xpath = f'//*[@id="search-results-container"]/div/ol/li[{i + 1}]/div/div/div[2]/div[1]/div[1]/div/div[2]/div[3]'
        profile_link_xpath = f'//*[@id="search-results-container"]/div/ol/li[{i + 1}]/div/div/div[2]/div[1]/div[1]/div/div[2]/div[1]/div[1]/a'

        # Попробуем получить данные, если элемент не найден, установим значение по умолчанию
        try:
            name = driver.find_element(By.XPATH, name_xpath).text.strip()
            
        except:
            name = "Имя не найдено, проверьте в ручную"

        try:
            # Попытка найти компанию по первому XPath
            company = driver.find_element(By.XPATH, company_xpath).text.strip()
        except:
            company = "Не указано"

        try:
            position = driver.find_element(By.XPATH, position_xpath).text.strip()
        except:
            position = "Не указано"

        try:
            geo = driver.find_element(By.XPATH, geo_xpath).text.strip()
        except:
            geo = "Не указано"

        try:
            profile_link = driver.find_element(By.XPATH, profile_link_xpath).get_attribute('href')
        except:
            profile_link = "Не указано"
            
        # Проверка на дублирование и создание доп строки для немецких имен
        if profile_link not in unique_links:
            data_list.append({'Name': name, 'Company': company, 'Position': position, 'GeoRegion': geo, 'Profile Link': profile_link, "email": " ", "Company by filter": company_by_filter})
            status_var.set("Добавление в таблицу профилей")
            tree.insert("", "end", values=(name, company, position, geo,  company_by_filter))
            unique_links.add(profile_link)
            count_company.add(company_by_filter)
        else:
            status_var.set("Профиль уже имеется в таблице")
        # Увеличиваем счетчик и обновляем текстовое поле с количеством спарсенных профилей
        company_data = company_list_entry.get().strip().split(',')  # Предполагаем, что компании вводятся через запятую
        parsed_count_var.set(f"Количество спарсенных профилей : {len(data_list)}, компаний: {len(count_company)}, осталось на парсинг: {len(company_data) - 1}")

    except Exception as e:
        print(f"Ошибка при парсинге профиля")

# Функция парсинга всех доступных профилей с имитацией действий пользователя
def goToNextPage():
    global page_counter
    control_event.wait()
    global parsing_active
    parsing_active = True
    result_element = WebDriverWait(driver, 10).until(EC.presence_of_element_located((By.XPATH, '/html/body/main/div[1]/div[2]/div[1]/div[2]/div/div[4]/span')))

    if "0 results" == result_element.text:
            control_event.wait()
            status_var.set("0 профайлов после применения фильтров, идем дальше")
            return

    while parsing_active:
        control_event.wait()
        time.sleep(2)
        slow_scroll()
        # Попытка нажать "Next" или остановка если на 10 странице
        try:
            status_var.set("Поиск кнопки Next 20 секунд")
            time.sleep(20)
            
            # Ожидание появления кнопки
            next_button = WebDriverWait(driver, 20).until(
                EC.presence_of_element_located((By.XPATH, '//button[@aria-label="Next"]'))
            )
            
            # Проверяем, доступна ли кнопка и активен ли парсинг
            if next_button.is_enabled() and parsing_active:
                page_counter += 1
                random_wait(10, 15)  # Ожидание перед нажатием кнопки
                status_var.set("Ожидаем перед нажатием кнопки Next от 10 до 15 секунд")
                
                # Пауза на каждую 5ю страницу
                if page_counter > 5:
                    save_to_csv_auto()
                    status_var.set("Остановка перед листанием страницы на 180 сек")
                    time.sleep(30)
                    page_counter = 0
                
                # Клик по кнопке
                driver.execute_script("arguments[0].click();", next_button)

                # Ожидание события или таймаут
                if not control_event.wait(timeout=10):
                    print("Таймаут ожидания события. Возвращаемся к основной логике.")

                # Ожидание после перехода на новую страницу
                status_var.set("Ожидание после перехода на новую страницу (от 3 до 6 секунд)")
                random_wait(3, 6)
            else:
                status_var.set("Завершен цикл")
                return
        except Exception:
            status_var.set("Конец")
            return

def run_filter_in_thread():
    global filter_thread
    filter_thread = threading.Thread(target=start_filter)
    filter_thread.start()
    
    monitor_thread = threading.Thread(target=monitor_requests)
    monitor_thread.start()
   

def start_filter():

    control_event.wait()
    # Получаем данные из полей ввода
    company_data = company_list_entry.get().strip().split(',')  # Предполагаем, что компании вводятся через запятую
    location_data = location_list_entry.get().strip().split(',')
    
    # Get the input from the Entry widget
    title_data = title_list_entry.get()

    # Split the string by commas, strip whitespace, and format it
    name_list = [name.strip() for name in title_data.split(',')]

    # Проверяем, если строка уже в формате "text" OR "text"
    if re.match(r'^"(.*?)"(\s*OR\s*"(.*?)")*$', title_data):
            # Если строка уже в правильном формате, оставляем её как есть
            pass
    else :
        # Если строка в формате "text, text", то делаем нужную обработку
        name_list = [name.strip() for name in title_data.split(',')]
        # Соединяем их с " OR " и оборачиваем в кавычки
        title_data = ' OR '.join([f'"{name}"' for name in name_list])


    # Генерация всех возможных комбинаций
    combinations = product(company_data, location_data)

    request_control = 0
    # Применяем фильтры для каждой комбинации
    for company, location in combinations:
        clear_browser_data_except_cookies()
        gc.collect()
        control_event.wait()
        global company_by_filter
        company_by_filter = company
        request_control += 1

        if company in company_data:
             company_data.remove(company)
             company_list_entry.delete(0, END)  # Очищаем текущее содержимое
             company_list_entry.insert(0, ', '.join(company_data))  # Вставляем обновленный список

        print ("Остановка будет через ", 10 -  request_control, "компаний")
        if request_control == 10:
            status_var.set("Ожидание 10 минут, чтобы не превышать лимит.")
            time.sleep(600)
            request_control = 0
            
        # Проверка наличия кнопки "Очистить"
        try:
            clear_button = driver.find_element(By.XPATH, '/html/body/main/div[1]/div[1]/div[2]/div[2]/button[2]')
            clear_button.click()  # Кликаем по кнопке, если она найдена
            time.sleep(2)
        except Exception:
            print("Кнопка 'Очистить' не найдена:")
        # Проверка наличия кнопки для очистки полей ключевых слов
        try:
            keywords_button = driver.find_element(By.XPATH, '/html/body/main/div[1]/div[2]/div[1]/div[1]/div[2]/div/div/div[1]/div[2]/button/li-icon')
            keywords_button.click()  # Очищаем поле, если кнопка найдена
        except Exception:
            print("Кнопка для очистки ключевых слов не найдена:")  # Логируем, если кнопка не найдена
        apply_filter(company.strip(), location.strip(), title_data)
        time.sleep(2)
        goToNextPage()
        

def apply_filter(company, location, title, max_retries=4):
    control_event.wait()
    # Проверка наличия кнопки "Очистить"
    try:
            clear_button = driver.find_element(By.XPATH, '/html/body/main/div[1]/div[1]/div[2]/div[2]/button[2]')
            clear_button.click()  # Кликаем по кнопке, если она найдена
            time.sleep(2)
            if not control_event.wait(timeout=10):  # Ждём не более 5 минут
                 print("Таймаут ожидания события. Возвращаемся к основной логике.")
    except Exception:
            print("Кнопка 'Очистить' не найдена:")  # Логируем, если кнопка не найдена


    # Функция, которая пытается применить фильтр с повторными попытками при ошибке
    def try_apply_filter(filter_type, xpath_button, xpath_input, filter_value, xpath_close_button):
        control_event.wait()
        attempts = 0
        while attempts < max_retries:
            try:
                status_var.set(f"Добавление фильтра {filter_value}")
                control_event.wait()
                # Нажимаем на кнопку фильтра
                filter_button = WebDriverWait(driver, 10).until(EC.presence_of_element_located((By.XPATH, xpath_button)))
                filter_button.click()
                control_event.wait()
                time.sleep(4)  # Ждем, чтобы фильтры применились
                # Заполняем поле ввода
                control_event.wait()
                input_field = WebDriverWait(driver, 10).until(EC.presence_of_element_located((By.XPATH, xpath_input)))
                input_field.send_keys(filter_value)
                control_event.wait()
                time.sleep(4)
                if filter_type == "местоположения":
                    control_event.wait()
                    li_element = WebDriverWait(driver, 10).until(EC.presence_of_element_located((By.XPATH, '/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[3]/div/fieldset[1]/div[3]/div[1]/ul/div/li[1]')))
                    li_element.click()
                    control_event.wait()
                    if not control_event.wait(timeout=10):  # Ждём не более 5 минут
                         print("Таймаут ожидания события. Возвращаемся к основной логике.")
                    time.sleep(4)
                    control_event.wait()
                else: input_field.send_keys(Keys.ENTER)

                time.sleep(4)

                # Закрываем фильтр
                control_event.wait()
                close_button = WebDriverWait(driver, 10).until(EC.presence_of_element_located((By.XPATH, xpath_close_button)))
                close_button.click()
                control_event.wait()
                if not control_event.wait(timeout=10):  # Ждём не более 5 минут
                        print("Таймаут ожидания события. Возвращаемся к основной логике.")
                
                return  # Если все прошло успешно, выходим из функции
            except Exception:
                control_event.wait()
                status_var.set(f"Ошибка при применении фильтра {filter_type}")
                attempts += 1
                driver.execute_script("location.reload()")
                if not control_event.wait(timeout=10):  # Ждём не более 5 минут
                         print("Таймаут ожидания события. Возвращаемся к основной логике.")
                time.sleep(10)
                if attempts < max_retries:
                    status_var.set(f"Попытка {attempts} из {max_retries}. Повторная попытка...")
                    time.sleep(5)  # Задержка перед повтором
                    try:
                        if filter_value == "company":
                            # Локатор для кнопки закрытия фильтра "Company"
                            company_closing = driver.find_element("xpath", '/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[1]/div/fieldset[1]/ul/li/div/div[3]/button')
                            company_closing.click()
                        elif filter_value == "location":
                            # Локатор для кнопки закрытия фильтра "Location"
                            location_closing = driver.find_element("xpath", '/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[3]/div/fieldset[1]/ul/li/div/div[2]/button')
                            location_closing.click()
                        elif filter_value == "title":
                            # Локатор для кнопки закрытия фильтра "Title"
                            keywords_closing = driver.find_element("xpath", '/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[2]/div/fieldset[2]/ul/li/div/div[3]/button')
                            keywords_closing.click()
                    except Exception:
                        pass

                else:
                    messagebox.showerror("Ошибка", f"Ошибка при применении фильтра {filter_type}. Попытки исчерпаны.")
                    break

    # Применение фильтра по компании
    if company:
        try_apply_filter("компании", 
                         '/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[1]/div/fieldset[1]/div/button/li-icon', 
                         '/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[1]/div/fieldset[1]/div[3]/div[1]/div[1]/div/input', 
                         company, 
                         '/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[1]/div/fieldset[1]/div[2]/button/li-icon')
    
    # Применение фильтра по местоположению
    if location:
        try_apply_filter("местоположения", 
                         '/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[3]/div/fieldset[1]/div/button/li-icon',
                         '/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[3]/div/fieldset[1]/div[3]/div[1]/div[1]/div/input',
                         location, 
                         '/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[3]/div/fieldset[1]/div[2]/button/li-icon')

    # Применение фильтра по должности
    if title:
        try_apply_filter("должности", 
                         '/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[2]/div/fieldset[2]/div/button/li-icon',
                         '/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[2]/div/fieldset[2]/div[3]/div[1]/div[1]/div/input',
                         title, 
                         '/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[2]/div/fieldset[2]/div[2]/button/li-icon')



    def process_results_with_retries(max_retries=3):
        control_event.wait()
        attempts = 0
        while attempts < max_retries:
            try:
                if not control_event.wait(timeout=10):  # Ждём не более 5 минут
                    print("Таймаут ожидания события. Возвращаемся к основной логике.")
                # Логика для обработки результатов
                result_element = WebDriverWait(driver, 10).until(EC.presence_of_element_located((By.XPATH, '/html/body/main/div[1]/div[2]/div[1]/div[2]/div/div[4]/span')))
                result_text = result_element.text  # Получаем текст, например, "76 results" или "1k"

                # Извлекаем только цифры из текста
                digits_only = ''.join(filter(str.isdigit, result_text))  # Извлекаем только цифры

                # Проверяем, есть ли цифры в тексте
                if digits_only:  # Если в тексте есть цифры
                    if "+" in result_text.lower():  # Если есть знак "+"
                        result_count = int(digits_only) * 1000  # Умножаем на 1000 для "k"
                    else:
                        result_count = int(digits_only)  # Преобразуем в целое число
                else:
                    result_count = 0  # Если цифр нет, присваиваем 0 или другое значение по умолчанию

                # Логика для сравнения количества результатов
                status_var.set("Сравниваем, если результаты больше 20")
                time.sleep(2)

                # Проверка, если количество результатов меньше 20
                if result_count < 20:
                    status_var.set("Удаление фильтра Title и перенос в Keywords")
                    # Находим и кликаем на кнопку, как указано
                    button_element = WebDriverWait(driver, 10).until(EC.presence_of_element_located((By.XPATH, '/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[2]/div/fieldset[2]/ul/li/div/div[3]/button/li-icon')))
                    button_element.click()
                    time.sleep(2)

                    # Находим поле ввода и отправляем должность с Enter
                    input_field = WebDriverWait(driver, 10).until(EC.presence_of_element_located((By.XPATH, '/html/body/main/div[1]/div[2]/div[1]/div[1]/div[2]/div/div/div[1]/label/div/div/input')))
                    input_field.send_keys(title)
                    input_field.send_keys(Keys.ENTER)
                    time.sleep(2)
                #Проверка, если количество результатов больше 2500 тыс
                if result_count > 1000:
                    status_var.set("Добавление Senior level")
                    # Кликаем на кнопку 'openBTN'
                    open_btn = driver.find_element(By.XPATH, "/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[2]/div/fieldset[3]/div/button")
                    open_btn.click()
                    time.sleep(4)  # Пауза 4 секунды

                    # Кликаем на элемент 'owner'
                    owner = driver.find_element(By.XPATH, "/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[2]/div/fieldset[3]/div[3]/div[1]/ul/div/li[5]/div")
                    owner.click()
                    time.sleep(4)  # Пауза 4 секунды


                    # Кликаем на элемент 'senior'
                    senior = driver.find_element(By.XPATH, "/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[2]/div/fieldset[3]/div[3]/div[1]/ul/div/li[9]/div")
                    senior.click()
                    time.sleep(4)  # Пауза 4 секунды


                    # Кликаем на элемент 'strategic'
                    strategic = driver.find_element(By.XPATH, "/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[2]/div/fieldset[3]/div[3]/div[1]/ul/div/li[8]/div")
                    strategic.click()
                    time.sleep(4)  # Пауза 4 секунды


                    # Кликаем на элемент 'vicePresident'
                    vice_president = driver.find_element(By.XPATH, "/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[2]/div/fieldset[3]/div[3]/div[1]/ul/div/li[4]/div")
                    vice_president.click()
                    time.sleep(4)  # Пауза 4 секунды

                    # Кликаем на элемент 'director'
                    director = driver.find_element(By.XPATH, "/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[2]/div/fieldset[3]/div[3]/div[1]/ul/div/li[2]/div")
                    director.click()
                    time.sleep(4)  # Пауза 4 секунды


                    # Кликаем на кнопку 'closeBtn'
                    close_btn = driver.find_element(By.XPATH, "/html/body/main/div[1]/div[1]/div[2]/div[1]/form/div/div[4]/fieldset[2]/div/fieldset[3]/div[2]/button")
                    close_btn.click()

                
                return  # Если все прошло успешно, выходим из функции

            except Exception:
                status_var.set(f"Ошибка при обработке результатов")
                attempts += 1
                if attempts < max_retries:
                    status_var.set(f"Попытка {attempts} из {max_retries}. Повторная попытка...")
                    time.sleep(5)  # Задержка перед повтором
                else:
                    messagebox.showerror("Ошибка", "Ошибка при обработке результатов. Попытки исчерпаны.")
                    break
    process_results_with_retries()



def load_excel_file():
    global loaded_company_data, loaded_location_data, loaded_title_data, loaded_domain_data, loaded_keywords_data
    
    file_path = filedialog.askopenfilename(
        filetypes=[("Excel files", "*.xlsx *.xls"), ("All files", "*.*")]
    )
    if not file_path:
        return
    
    try:
        df = pd.read_excel(file_path)

        if "Company" in df.columns:
            company_list_entry.delete(0, 'end')
            loaded_company_data = list(df["Company"].dropna().astype(str))
            company_list_entry.insert(0, ', '.join(loaded_company_data))

        if "Location" in df.columns:
            location_list_entry.delete(0, 'end')
            loaded_location_data = list(df["Location"].dropna().astype(str))
            location_list_entry.insert(0, ', '.join(loaded_location_data))

        if "Title" in df.columns:
            title_list_entry.delete(0, 'end')
            loaded_title_data = list(df["Title"].dropna().astype(str))
            title_list_entry.insert(0, ', '.join(loaded_title_data))

        messagebox.showinfo("Успех", "Данные успешно загружены из Excel файла.")

    except Exception as e:
        messagebox.showerror("Ошибка", f"Ошибка при загрузке файла: {e}")

# Функция для очистки данных в Treeview
def clear_treeview():
    if data_list:
        data_list.clear()
    for item in tree.get_children():
        tree.delete(item)

def save_to_csv():
    status_var.set("Сохранение в файл")
    if data_list:
        # Преобразуем data_list в DataFrame
        df = pd.DataFrame(data_list)
        
        # Проверяем, есть ли столбец Name
        if "Name" not in df.columns:
            messagebox.showerror("Ошибка", "Нет столбца 'Name' в данных")
            return  # Возвращаемся, если столбец отсутствует
        
        # Удаляем строки с указанными значениями в столбце "Name"
        df = df[~df["Name"].isin(["Имя не найдено, проверьте в ручную", "Iмya нe найдeно, провeрьтe в руchнуyu"])]
        
        # Разбиваем данные на группы
        df["Name Length"] = df["Name"].apply(lambda x: len(str(x).split()) if pd.notnull(x) else 0)
        names_len_2 = df[df["Name Length"] == 2]
        names_len_more_2 = df[df["Name Length"] > 2]
        names_not_specified = df[df["Name Length"] == 0]  # Пустые имена
        
        # Выбираем путь для сохранения файла
        file_path = filedialog.asksaveasfilename(
            defaultextension=".xlsx",
            filetypes=[("Excel files", "*.xlsx"), ("All files", "*.*")],
            title="Сохранить файл как"
        )
        
        if file_path:
            try:
                # Сохраняем в Excel с разными листами
                with pd.ExcelWriter(file_path, engine="xlsxwriter") as writer:
                    names_len_2.drop(columns=["Name Length"]).to_excel(writer, index=False, sheet_name="Names len 2")
                    names_len_more_2.drop(columns=["Name Length"]).to_excel(writer, index=False, sheet_name="Names len more 2")
                    names_not_specified.drop(columns=["Name Length"]).to_excel(writer, index=False, sheet_name="Не указано")
                
                messagebox.showinfo("Информация", f"Данные сохранены: {file_path}")
            except Exception as e:
                messagebox.showerror("Ошибка", f"Не удалось сохранить файл: {e}")
    else:
        messagebox.showwarning("Предупреждение", "Нет данных для сохранения.")

def save_to_csv_auto():
    # Проверяем, есть ли данные для сохранения
    if not data_list:
        return  # Завершаем функцию, если данных нет

    # Преобразуем data_list в DataFrame
    df = pd.DataFrame(data_list)

    # Проверяем, есть ли столбец Name
    if "Name" not in df.columns:
        return  # Завершаем функцию, если столбец отсутствует

    # Удаляем строки с указанными значениями в столбце "Name"
    df = df[~df["Name"].isin(["Имя не найдено, проверьте в ручную", "Iмya нe найдeно, провeрьтe в руchнуyu"])]

    # Разбиваем данные на группы
    df["Name Length"] = df["Name"].apply(lambda x: len(str(x).split()) if pd.notnull(x) else 0)
    names_len_2 = df[df["Name Length"] == 2]
    names_len_more_2 = df[df["Name Length"] > 2]
    names_not_specified = df[df["Name Length"] == 0]  # Пустые имена

    # Определяем путь для сохранения файла на рабочий стол
    desktop_path = os.path.join(os.path.expanduser("~"), "Desktop")
    file_name = f"Saved_Data_{datetime.now().strftime('%Y%m%d')}.xlsx"
    file_path = os.path.join(desktop_path, file_name)

    try:
        if os.path.exists(file_path):
            # Если файл существует, открываем его и добавляем данные
            with pd.ExcelWriter(file_path, engine="openpyxl", mode="a", if_sheet_exists="overlay") as writer:
                names_len_2.drop(columns=["Name Length"]).to_excel(writer, index=False, sheet_name="Names len 2", header=False, startrow=writer.sheets["Names len 2"].max_row)
                names_len_more_2.drop(columns=["Name Length"]).to_excel(writer, index=False, sheet_name="Names len more 2", header=False, startrow=writer.sheets["Names len more 2"].max_row)
                names_not_specified.drop(columns=["Name Length"]).to_excel(writer, index=False, sheet_name="Не указано", header=False, startrow=writer.sheets["Не указано"].max_row)
        else:
            # Если файла нет, создаем новый
            with pd.ExcelWriter(file_path, engine="xlsxwriter") as writer:
                names_len_2.drop(columns=["Name Length"]).to_excel(writer, index=False, sheet_name="Names len 2")
                names_len_more_2.drop(columns=["Name Length"]).to_excel(writer, index=False, sheet_name="Names len more 2")
                names_not_specified.drop(columns=["Name Length"]).to_excel(writer, index=False, sheet_name="Не указано")
    except Exception:
        pass  # Игнорируем ошибки

title = Label(window, text="Parsing", font=("Helvetica", 22, "bold"), bg="#F0F4F8", fg="#333333")
title.grid(row=0, column=0, columnspan=2, pady=10)

# Создание фрейма для кнопок
frame = Frame(window, bg="#F0F4F8")
frame.grid(row=1, column=0, padx=10, pady=10)

# Кнопки
open_button = Button(frame, text="Открыть браузер", command=open_browser)
open_button.grid(row=1, column=0, padx=5, pady=5)

load_excel_button = Button(frame, text="Загрузить Excel файл", command=load_excel_file)
load_excel_button.grid(row=2, column=0, padx=5, pady=5)

stop_button = Button(frame, text="Очистить данные", command=clear_treeview)
stop_button.grid(row=3, column=0, padx=5, pady=5)

save_button = Button(frame, text="Сохранить в CSV", command=save_to_csv)
save_button.grid(row=4, column=0, padx=5, pady=5)

# Кнопка для применения фильтров
start_button = Button(frame, text="Начать парсинг", command=run_filter_in_thread)
start_button.grid(row=6, column=0, padx=5, pady=5)

# Добавляем текст с количеством спарсенных профилей
parsed_count_label = Label(window, textvariable=parsed_count_var, font=("Helvetica", 12), bg="#F0F4F8", fg="#333333")
parsed_count_label.grid(row=0, column=2, padx=10, pady=10)

# Создание метки для отображения статуса
status_label = tk.Label(window, textvariable=status_var, font=("Helvetica", 12), bg="#F0F4F8", fg="#333333")
status_label.grid(row=1, column=2, padx=10, pady=0)

# Создание фрейма для ввода данных по центру
input_frame = Frame(window, bg="#F0F4F8")
input_frame.grid(row=1, column=1, padx=10, pady=10)

# Поля ввода для различных списков
company_list_label = Label(input_frame, text="Список компаний:", bg="#F0F4F8", fg="#333333")
company_list_label.grid(row=0, column=0, padx=5, pady=5)
company_list_entry = Entry(input_frame, width=40)
company_list_entry.grid(row=1, column=0, padx=5, pady=5)

location_list_label = Label(input_frame, text="Список местоположений:", bg="#F0F4F8", fg="#333333")
location_list_label.grid(row=2, column=0, padx=5, pady=5)
location_list_entry = Entry(input_frame, width=40)
location_list_entry.grid(row=3, column=0, padx=5, pady=5)

title_list_label = Label(input_frame, text="Список должностей:", bg="#F0F4F8", fg="#333333")
title_list_label.grid(row=4, column=0, padx=5, pady=5)
title_list_entry = Entry(input_frame, width=40)
title_list_entry.grid(row=5, column=0, padx=5, pady=5)


# Treeview для отображения данных
tree = ttk.Treeview(window, columns=("Name", "Company By linkedin", "Position", "GeoRegion", "company by filter"), show="headings")
tree.heading("Name", text="Имя")
tree.heading("Company By linkedin", text="Компания по линкедину")
tree.heading("Position", text="Должность")
tree.heading("GeoRegion", text="Регион")
tree.heading("company by filter", text="Комания через фильтр")

# Добавляем полосу прокрутки
scrollbar = ttk.Scrollbar(window, orient="vertical", command=tree.yview)
tree.configure(yscrollcommand=scrollbar.set)
# Размещаем виджет Treeview и полосу прокрутки в окне
tree.grid(row=2, column=0, columnspan=3, pady=20, padx=10)
scrollbar.grid(row=2, column=3, sticky="ns", pady=20)

window.mainloop()
