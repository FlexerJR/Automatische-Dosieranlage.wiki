Welcome to the Automatische-Dosieranlage wiki!

Here comes a list of all datapoint (now) with explanation (later).

But step by step....

***

`0_userdata.0.Pool.Dosieranlage.Chlor_Abgegeben`

This DP will tell you if chlorine was released or not. DP will be reset after a timer of 55 minutes. When timer has stoped a new release of PH- or chlorine is possible.

***
`0_userdata.0.Pool.Dosieranlage.Chlor_Automatik_Abgabe`

This DP will allow the script and the pump to release chlorine if active

***
`0_userdata.0.Pool.Dosieranlage.Chlor_Fehler`

This DP will be triggered true if there is no change in the redox value. Normally redox will rise after release of chlorine. If there is no change, an error message will be triggered via telegram. The reset of this dp will take place when a new release of chlorine is triggered

***
`0_userdata.0.Pool.Dosieranlage.Chlor_KorrekturSchritte_Sekunden`

Default 5 seconds. Depending on your pool size you can increase or decrease this value. When the runtime of the chlorine pump is to low this amount of seconds will be added for the next release. Greater value, bigger steps of correction. Be careful.

***
`0_userdata.0.Pool.Dosieranlage.Chlor_Laufzeit_aktuell`
Actual runtime in seconds for chlorine pump

***
`0_userdata.0.Pool.Dosieranlage.Chlor_Laufzeit_alt`
***
`0_userdata.0.Pool.Dosieranlage.Chlor_Trend_Laufzeit`
***
`0_userdata.0.Pool.Dosieranlage.PH_Automatik_Abgabe`
***
`0_userdata.0.Pool.Dosieranlage.PH_Differenz_nach_Abgabe`
***
`0_userdata.0.Pool.Dosieranlage.PH_KorrekturSchritte_Sekunden`
***
`0_userdata.0.Pool.Dosieranlage.PH_Minus_Abgegeben`
***
`0_userdata.0.Pool.Dosieranlage.PH_Minus_Fehler`
***
`0_userdata.0.Pool.Dosieranlage.PH_Minus_Laufzeit_aktuell`
***
`0_userdata.0.Pool.Dosieranlage.PH_Minus_Laufzeit_alt`
***
`0_userdata.0.Pool.Dosieranlage.PH_Trend_Laufzeit`
***
`0_userdata.0.Pool.Dosieranlage.PH_Wert_Max`
***
`0_userdata.0.Pool.Dosieranlage.PH_Wert_Maximum`
***
`0_userdata.0.Pool.Dosieranlage.PH_Wert_ist`
***
`0_userdata.0.Pool.Dosieranlage.PH_bei_Abgabe`
***
`0_userdata.0.Pool.Dosieranlage.PH_nach_Abgabe`
***
`0_userdata.0.Pool.Dosieranlage.Pool_abgedeckt`
***
`0_userdata.0.Pool.Dosieranlage.Pumpe1`
***
`0_userdata.0.Pool.Dosieranlage.Pumpe2`
***
`0_userdata.0.Pool.Dosieranlage.Pumpe3`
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
***
`0_userdata.0.Pool.Dosieranlage.Temperatur`
