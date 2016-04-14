
{| class="wikitable"
! colspan=5|Bank 1 !! ______ !! colspan=5|Bank 2
|-
!Pin	!! Signal	!! rowspan=32| -- !! Pin	!! Signal	!! rowspan=32| !! Pin	!! Signal	!! rowspan=32| -- !! Pin	!! Signal
|-
|1	|| PWR_UP	|| 2	|| SRESET	|| 61	|| VCC_5V	|| 62	|| RTC_BAT
|-
|3	|| GND	|| 4	|| GND	|| 63	|| VCC_IO	|| 64	|| VCC_AUX
|-
|5	|| TXP0	|| 6	|| RXP0	|| 65	|| GND	|| 66	|| GND
|-
|7	|| TXN0	|| 8	|| RXN0	|| 67	|| TXP8	|| 68	|| RXP8
|-
|9	|| GND	|| 10	|| GND	|| 69	|| TXP8	|| 70	|| RXP8
|-
|11	|| TXP1	|| 12	|| RXP1	|| 71	|| GND	|| 72	|| GND
|-
|13	|| TXN1	|| 14	|| RXN1	|| 73	|| TXP9	|| 74	|| RXP9
|-
|15	|| GND	|| 16	|| GND	|| 75	|| TXP9	|| 76	|| RXP9
|-
|17	|| TXP2	|| 18	|| RXP2	|| 77	|| GND	|| 78	|| GND
|-
|19	|| TXN2	|| 20	|| RXN2	|| 79	|| GPIO_STAT_ON_OFF	|| 80	|| GPIO_STAT_EX0
|-
|21	|| GND	|| 22	|| GND	|| 81	|| GPIO_STAT_ALARM	|| 82	|| GPIO_STAT_EX1
|-
|23	|| TXP3	|| 24	|| RXP3	|| 83	|| GPIO_STAT_FN	|| 84	|| GPIO_STAT_EX2
|-
|25	|| TXN3	|| 26	|| RXN3	|| 85	|| GPIO_STAT_FS	|| 86	|| GPIO_STAT_EX3
|-
|27	|| GND	|| 28	|| GND	|| 87	|| BOOT_SEQ0	|| 88	|| ALARM
|-
|29	|| IRQ0	|| 30	|| IRQ3	|| 89	|| BOOT_SEQ1	|| 90	|| BOOT_SEQ3
|-
|31	|| IRQ1	|| 32	|| FN_RESET	|| 91	|| BOOT_SEQ2	|| 92	|| BOOT_SEQ4
|-
|33	|| IRQ2	|| 34	|| FS_RESET	|| 93	|| GND	|| 94	|| GND
|-
|35	|| GND	|| 36	|| GND	|| 95	|| GBE_TX0	|| 96	|| GBE_RX0
|-
|37	|| TXP4	|| 38	|| RXP4	|| 97	|| GBE_TX1	|| 98	|| GBE_RX1
|-
|39	|| TXN4	|| 40	|| RXN4	|| 99	|| GBE_TX2	|| 100	|| GBE_RX2
|-
|41	|| GND	|| 42	|| GND	|| 101	|| GBE_TX3	|| 102	|| GBE_RX3
|-
|43	|| TXP5	|| 44	|| RXP5	|| 103	|| GBE_TX_CTRL	|| 104	|| GBE_RX_CTRL
|-
|45	|| TXN5	|| 46	|| RXN5	|| 105	|| GBE_TX_CLK	|| 106	|| GBE_RX_CLK
|-
|47	|| GND	|| 48	|| GND	|| 107	|| GBE_MDIO	|| 108	|| GND
|-
|49	|| TXP6	|| 50	|| RXP6	|| 109	|| GBE_MDC	|| 110	|| UART_RXD1
|-
|51	|| TXN6	|| 52	|| RXN6	|| 111	|| GND	|| 112	|| UART_TXD1
|-
|53	|| GND	|| 54	|| GND	|| 113	|| UART_RXD0	|| 114	|| I2C_SDA
|-
|55	|| TXP7	|| 56	|| RXP7	|| 115	|| UART_TXD0	|| 116	|| I2C_SCL
|-
|57	|| TXN7	|| 58	|| RXN7	|| 117	|| VCC_48V	|| 118	|| GND_PWR
|-
|59	|| GND	|| 60	|| GND	|| 119	|| VCC_48V	|| 120	|| GND_PWR
|-
|}

The exact positioning of the daughter card connector is still not fixed, but it will probably ressemble the one in the current feasability layout.
