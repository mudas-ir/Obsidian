# **Resistor Key Specifications**

1. **Tolerance**
    Indicates variation from the nominal value.    
    It’s given as **±1%, ±5%, ±10%, etc.**  
    E.g., A **100 Ω ±5% resistor means the actual value could vary between 95 Ω and 105 Ω**.
    
2.   **Power Rating (Wattage)**
    1. Indicates how much **power** the resistor can safely dissipate as **heat**. Common ratings: 1/16W, 1/8W, 1/4W, 1/2W, 1W, 2W, 5W.
       For example:
		If a resistor has a rating of 1/4 W, it means:
		- It is designed to dissipate up to 0.25 watts of power under specified conditions.
		- If it dissipates more power than it can safely handle, it may become excessively hot.
		- It may get damaged, burn, or stop working correctly.
		Important: Wattage does not tell us how much power the resistor always consumes. It tells us how much power it is designed to handle safely.
    2. It depends on 
        1. Physical size
        2. Material & construction (thick film, thin film, metal strip)
        3. Ambient temperature (derating applies at high temps)
        
        ![Power-rating-of-resister](https://cdn.ewskills.com/articles/resistor/text/0-Power-Rating-of-Resistor.webp)
        
1. **Temperature Coefficient of Resistance (TCR)**  
    Indicates resistance change per °C (ppm/°C). Low TCR (<50 ppm/°C) is preferred in precision circuits.  
    **It is expressed in:**  
    ppm/°C (parts per million per degree Celsius).  
    %/°C (percent per degree Celsius, where 1% = 10,000 ppm).
    
    ![TCR-graph](https://cdn.ewskills.com/articles/resistor/text/TCR-vs-Resistance-chart.webp)
    
2.   **Voltage Rating**
    1. The voltage rating of a resistor is the **maximum voltage that can be applied across its terminals without risking damage**.
    2. Often overlooked in low-voltage circuits, but critical in high-voltage applications.
3. **Noise**
    1. Resistors generate noise voltage caused by the random motion of electrons.
    2. **Noise** in the resistor **depends on the** **current, temperature, resistor material** and the **construction of the resistor**.
    3. **Carbon film and composition resistors are noisy** and unsuitable for sensitive circuits, while **metal film resistors are ideal for low-noise precision applications like audio and medical devices**.
4. **Power Derating Curve**
    1. The curve indicates that rated **power dissipation decreases with rising ambient temperature**.
    2. It helps ensure reliability by indicating safe operating limits beyond the rated temperature. 
        
        ![Temperature-derating-curve](https://cdn.ewskills.com/articles/resistor/text/0-temprature-derating-curve-digikey.webp)