Welcome to the Automatische-Dosieranlage wiki! <br>


![1a05a62c20787f3ede8a0c5e04416dbe](https://github.com/user-attachments/assets/8bb44ea1-03fd-4e27-a170-6c3269f5f9dd)



Here comes a list of all datapoint (now) with explanation (later).

But step by step....

***

`0_userdata.0.Pool.Dosieranlage.Chlor_Abgegeben`

This DP will tell you if chlorine was released or not. DP will be reset after a timer of 55 minutes. When timer has stoped a new release of PH- or chlorine is possible.
***
`0_userdata.0.Pool.Dosieranlage.Chlor_Automatik_Abgabe`

This DP will allow the script and the pump to release chlorine if true
***
`0_userdata.0.Pool.Dosieranlage.Chlor_Fehler`

This DP will be triggered true if there is no change in the redox value. Normally redox will rise after release of chlorine. If there is no change, an error message will be triggered via telegram. The reset of this dp will take place when a new release of chlorine is triggered
***
`0_userdata.0.Pool.Dosieranlage.Chlor_KorrekturSchritte_Sekunden`

Default 5 seconds. Depending on your pool size you can increase or decrease this value. When the runtime of the chlorine pump is too low this amount of seconds will be added for the next release. Greater value, bigger steps of correction. Be careful.
***
`0_userdata.0.Pool.Dosieranlage.Chlor_Laufzeit_aktuell`

Actual runtime in seconds for chlorine pump
***
`0_userdata.0.Pool.Dosieranlage.Chlor_Laufzeit_alt`

Value of previous chlorine runtime
***
`0_userdata.0.Pool.Dosieranlage.Chlor_Trend_Laufzeit`

Will show the trend of runtime. UP, EQUAL, DOWN
***
`0_userdata.0.Pool.Dosieranlage.PH_Automatik_Abgabe`

This DP will allow the script and the pump to release pH- if true
***
`0_userdata.0.Pool.Dosieranlage.PH_Differenz_nach_Abgabe`

Calculated difference between PH_bei_Abgabe and PH_nach_Abgabe
***
`0_userdata.0.Pool.Dosieranlage.PH_KorrekturSchritte_Sekunden`

Default 5 seconds. Depending on your pool size you can increase or decrease this value. When the runtime of the pH- pump is too low this amount of seconds will be added for the next release. Greater value, bigger steps of correction. Be careful.
***
`0_userdata.0.Pool.Dosieranlage.PH_Minus_Abgegeben`

True if pH- was released. Will trigger a countdown off 55 minutes for next measurement and calulation
***
`0_userdata.0.Pool.Dosieranlage.PH_Minus_Fehler`

If any failure was triggered, this DP is true
***
`0_userdata.0.Pool.Dosieranlage.PH_Minus_Laufzeit_aktuell`

Actual runtime of pH- pump
***
`0_userdata.0.Pool.Dosieranlage.PH_Minus_Laufzeit_alt`

Value of previous pH- runtime
***
`0_userdata.0.Pool.Dosieranlage.PH_Trend_Laufzeit`

Will show the trend of runtime. UP, EQUAL, DOWN
***
`0_userdata.0.Pool.Dosieranlage.PH_Wert_Maximum`

Maximum pH value. If pH is higher than maximum pH- will be released
***
`0_userdata.0.Pool.Dosieranlage.PH_Wert_ist`

Actual pH value
***
`0_userdata.0.Pool.Dosieranlage.PH_bei_Abgabe`

pH value at time of pH- release
***
`0_userdata.0.Pool.Dosieranlage.PH_nach_Abgabe`

pH value will be saved in this DP for comparison and calculation.
***
`0_userdata.0.Pool.Dosieranlage.Pool_abgedeckt`
***
`0_userdata.0.Pool.Dosieranlage.Pumpe1`

true=Pump_1 on false=Pump_1 off
***
`0_userdata.0.Pool.Dosieranlage.Pumpe2`

true=Pump_2 on false=Pump_2 off
***
`0_userdata.0.Pool.Dosieranlage.Pumpe3`

true=Pump_2 on false=Pump_2 off
***
`0_userdata.0.Pool.Dosieranlage.Redox_Differenz_nach_Abgabe`
***
`0_userdata.0.Pool.Dosieranlage.Redox_Minimum`
***
`0_userdata.0.Pool.Dosieranlage.Redox_Tolleranz`
***
`0_userdata.0.Pool.Dosieranlage.Redox_Wert_ist`
***
`0_userdata.0.Pool.Dosieranlage.Redox_Zielwert`

***
`0_userdata.0.Pool.Dosieranlage.Redox_bei_Abgabe`

***
`0_userdata.0.Pool.Dosieranlage.Redox_nach_Abgabe`


***
`0_userdata.0.Pool.Dosieranlage.Telegram_Empfaenger`

Just enter your Telegram name. Make sure Telegram function is set to right instance.
***
`0_userdata.0.Pool.Dosieranlage.Temperatur`
