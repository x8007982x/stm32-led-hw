# STM32F103C8T6 LED：HW1 與 HW2

開發板是 STM32F103C8T6，用 Keil µVision 與 ST-LINK 燒錄。兩份作業都控制 PC13 的 LED，差別只在 `main.c` 的閃燈方式。

## HW1

`HW1/main.c`

PC13 一直約每秒切換一次。

## HW2

`HW2/main.c`

同一顆 LED 每一輪依序三種節奏：

1. 快閃：第一階段判定為異常
2. 短閃後暫停：第二階段複核後仍為異常
3. 約每秒一次、只閃兩下：正常流量，沿用 HW1 的節奏

對應的專研主題是「基於 AI Agent 分析防火牆日誌行為異常」。
