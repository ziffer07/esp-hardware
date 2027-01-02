## Reading Sensor Data

In this repo we will build up from the led code. Here, we will connect a DHT pressure and temperature sensor and take data input from it using I2C. 

What is different here, is the use of panic handler. In this, we use ```use esp_backtrace as _ ```. The panic_handler feature of esp_backtrace provides the panic handler and also gives useful support to backtrace when something goes wrong.

