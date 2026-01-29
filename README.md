# CSC315 Remote Demo App 

This is an application that uses a REST API with the Repository structure, to fetch data from JSONPlaceholder and displays it in a list.

## Screenshot

![App Screenshot](screenshot.png)

##  Core Features

* **GET Request:** Fetches a list of posts from `https://jsonplaceholder.typicode.com/posts`.
* **POST Request:** Includes logic to create new posts via the Repository.
* **Asynchronous UI:** Uses `FutureBuilder` to handle loading states and data display.
* **Clean Architecture:** Separates logic into distinct layers (UI, Data, Logic).


## How to oPen this app

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/kem-codes/csc315_remote_demo.git](https://github.com/kem-codes/csc315_remote_demo.git)
    cd csc315_remote_demo
    ```

2.  **Install dependencies:**
    ```bash
    flutter pub get
    ```

3.  **Run the app:**
    (Recommended to run on Chrome if Android emulators are not set up)
    ```bash
    flutter run -d chrome
    ```
