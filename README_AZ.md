# ForexGPT Signal – Android layihəsi

Bu ZIP Android Studio-da açılan **mənbə kod layihəsidir**, hazır APK deyil.

## Nə var?
- Forex cütləri: EUR/USD, GBP/USD, USD/JPY, USD/CHF, AUD/USD, USD/CAD, NZD/USD, EUR/GBP
- EMA 9/21/50, SMA 20, RSI, MACD, ADX, Stochastic, CCI, Williams %R
- Bollinger Bands, ATR, Ichimoku (Tenkan/Kijun)
- Şam fiqurlarının sadə tanınması: Engulfing, Hammer, Shooting Star, Doji
- Dəstək/müqavimət və Fibonacci səviyyəsi
- Bir neçə göstəricinin səsverməsi; kifayət qədər təsdiq yoxdursa GÖZLƏ
- 5–30 saniyə seçimlərində siqnalı bloklayır, çünki istifadə olunan pulsuz mənbə real saniyəlik tick vermir. 1, 3, 5 və 10 dəqiqəlik şamlar 1 dəqiqəlik məlumatdan qruplaşdırılır.

## Məlumat mənbəyi məhdudiyyəti
Məlumat Yahoo Finance chart endpoint-indən eksperimental alınır. Bu rəsmi broker API-si deyil, dəyişə və ya işləməyə bilər. Qiymət Pocket Option ilə eyni olmaya bilər. Forex həcm məlumatı da etibarlı real bazar həcmi deyil.

## Açmaq
Android Studio-da bu qovluğu aç: `ForexGPTSignal_Complete`.
Android Studio Gradle sinxronizasiyasını tamamladıqdan sonra telefona Run et.

## Vacib
Bu layihə maliyyə məsləhəti deyil və qazanc/dəqiqlik zəmanəti vermir. Real puldan əvvəl demo və tarixçə üzrə test vacibdir.
