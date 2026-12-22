115-1_FinalProject_D1515392_陳品任
# IoT 宿舍環境與水位監測系統 (D1515392)

這個專題是用 ESP32 和 Node-RED 做的一套宿舍環境與水位監測系統。大概成三個部分：ESP32 負責測量溫濕度跟水位、控制現場的燈號，中間透過 Wi-Fi 連到 MQTT （`mqtt.clearsky.idv.tw`，Port是 `1883`，兩邊都用 QoS `0`）來傳資料，感測數值會送到 `D1515392/aita/esp32/data`，控制指令則從 `D1515392/aita/esp32/cmd` 收到；最後由 Node-RED 把數字畫成儀表板跟折線圖，也會顯示距離和燈號狀態，也有遠端控制按鈕。