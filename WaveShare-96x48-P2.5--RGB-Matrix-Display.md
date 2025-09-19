Amazon Affiliate link (ChuckBuilds gets a small commission if you purchase): https://amzn.to/4pDRneH

While using the AdaFruit RGB Matrix Bonnet: https://www.adafruit.com/product/3211, This RGBMatrix worked with the below settings. 
IMPORTANT: You MUST solder the E-pad on the BOTTOM of the Bonnet to "8". 

"display": {
        "hardware": {
            "rows": 48,
            "cols": 96,
            "chain_length": 1,
            "parallel": 1,
            "brightness": 95,
            "hardware_mapping": "adafruit-hat-pwm",
            "scan_mode": 0,
            "multiplexing": 0,
            "row_address_type": 0,
            "panel_type": "FM6126A",
            "pwm_bits": 9,
            "pwm_dither_bits": 1,
            "pwm_lsb_nanoseconds": 130,
            "disable_hardware_pulsing": false,
            "inverse_colors": false,
            "show_refresh_rate": false,
            "limit_refresh_rate_hz": 120
        },