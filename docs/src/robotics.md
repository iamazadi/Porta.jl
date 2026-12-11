```@meta
Description = "Applied Robotics"
```

# Applied Robotics


```@raw html
<div dir = "rtl">
<h1>
رباتیک کاربردی
</h1>
<h2>
کنترل موتورهای یک ربات
</h2>
<h3>
محاسبه زاویه‌های تتا یک و تتا دو توسط سینماتیک ربات
</h3>
<p>
معادله مستقیم سینماتیک ربات:
</p>
</div>
```

``A = \begin{bmatrix} A_x \\ A_y \end{bmatrix}‍‍‍‍``

![inverse kinematics](./assets/applied_robotics/inverse_kinematics.png)

```@raw html
<div dir = "rtl">
<ul>
<li>
موتور ۱: M یک
</li>
<li>
موتور ۲: M دو
</li>
<li>
رابط L
</li>
</ul>
</div>
```

![robot arm](./assets/applied_robotics/robot_arm.png)

``L^2 = L_1^2 + L_2^2 + 2 L_1 L_2 cos(\theta_2)``

``L^2 - L_1^2 - L_2^2 = 2 L_1 L_2 cos(\theta_2)``

``cos(\theta_2) = \frac{L^2 - L_1^2 - L_2^2}{2 L_1 L_2}``

``A_x = L_1 cos(\theta_1) + L_2 cos(\theta_1 + \theta_2)``

``A_y = L_1 sin(\theta_1) + L_2 sin(\theta_1 + \theta_2)``

``L^2 = A_x^2 + A_y^2``

``cos(\theta_2) = \frac{A_x^2 + A_y^2 - L_1^2 - L_2^2}{2 L_1 L_2} \ \longrightarrow \theta_2``

``cos(\alpha) = \frac{L_1 + L_2 cos(\theta_2)}{L} \ \longrightarrow \alpha``

``\frac{A_y}{A_x} = tan(\theta_1 + \alpha) \longrightarrow \theta_1 + \alpha \longrightarrow \ \theta_1``

```@raw html
<div dir = "rtl">
<h2>
ژاکوبین
</h2>
<h3>
تعریف ریاضی
</h3>
<h4>
تعریف نگاشت
</h4>
<p>
در ریاضی، از نگاشت برای فرق گذاشتن میان تابع‌های ویژه استفاده می‌شود. برای مثال، یک نگاشت خطی ناظر بر تشابه در میان فضاهای برداری است، در حالی که اصطلاح  تابع خطی می‌تواند به این معنی به کار برده شود یا به معنی چند جمله‌ای خطی باشد
(تابعی که به شکل خط در دستگاه مختصات دکارتی رسم می‌شود). در هر شاخه از ریاضی نگاشت معنی تخصصی پیدا می‌کند. به عنوان نمونه، یک نگاشت در توپولوژی یعنی تبدیل پیوسته، در جبر خطی یعنی تبدیل خطی، و غیره. نگاشت‌هایی از نوع خاص همچنین اصطلاح ویژه خود را دارند: همریختی در جبر، ایزومتری در هندسه، عملگر در آنالیز ریاضی، و نمایش گروه در نظریه‌ی گروه‌ها.
</p>
<p>
فرض کنید یک نگاشت یا تابع برداری داشته باشیم که n متغیر ورودی را به m متغیر خروجی تبدیل می‌کند.
</p>
</div>
```

``f: \mathbb{R}^n \longrightarrow \mathbb{R}^m``

``X = \begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ \vdots \\ x_n \end{bmatrix}‍‍‍‍``

``f(X) = \begin{bmatrix} f_1(x_1, x_2, \cdots, x_n) \\ f_2(x_1, x_2, \cdots, x_n) \\ \vdots \\ f_m(x_1, x_2, \cdots, x_n) \end{bmatrix}‍‍‍‍``

``\dot{A} = \begin{bmatrix} \dot{A_x} \\ \dot{A_y} \end{bmatrix}``

``\dot{\theta} = \begin{bmatrix} \dot{\theta_1} \\ \dot{\theta_2} \end{bmatrix}``

![Jacobian](./assets/applied_robotics/jacobian.png)

```@raw html
<div dir = "rtl">
<p>
ماتریس ژاکوبین را که با حرف J نمایش می‌دهند و یک ماتریس با ابعاد m در n می‌باشد، از تمام مشتقات جزيی مرتبه اول است.
</p>
</div>
```

``J = \frac{\partial f}{\partial x} = \begin{bmatrix} \frac{\partial f_1}{\partial x_1} & \frac{\partial f_1}{\partial x_2} & \cdots & \frac{\partial f_1}{\partial x_n} \\ \frac{\partial f_2}{\partial x_1} & \frac{\partial f_2}{\partial x_2} & \cdots & \frac{\partial f_2}{\partial x_n} \\ \vdots & \vdots & \ddots & \vdots \\ \frac{\partial f_m}{\partial x_1} & \frac{\partial f_m}{\partial x_2} & \cdots & \frac{\partial f_m}{\partial x_n} \end{bmatrix}``

```@raw html
<div dir = "rtl">
<h4>
تعریف هندسی و فیزیکی ژاکوبین
</h4>
<p>
ماتریس ژاکوبین بهترین تقریب خطی یک تابع غیر خطی در همسایگی یک نقطه‌ی مشخص مانند ایکس صفر را فراهم می‌کند.
</p>
<h4>
مثال
</h4>
</div>
```

``f(x) = f(x_0) + J(x_0)(x - x_0)``

```@raw html
<div dir = "rtl">
<p>
یا بر حسب دیفرانسیل این رابطه نشان می‌دهد که چگونه یک تغییر کوچک در فضای ورودی dx به تغییر در فضای خروجی df نگاشت می‌شود.
</p>
</div>
```

``df = J \cdot dx``

```@raw html
<div dir = "rtl">
<h4>
مثال
</h4>
<p>
فرض کنید تبدیل مختصات قطبی به دکارتی را داریم.
</p>
</div>
```

``\left\{ \begin{array}{l} x(r, \theta) = r \ cos(\theta) \\ y(r, \theta) = r \ sin(\theta) \end{array} \right.``

``q = \begin{bmatrix} r & \theta \end{bmatrix}^T``

``f = \begin{bmatrix} x & y \end{bmatrix}^T``

``m = n = 2``

```@raw html
<div dir = "rtl">
<p>
در اینجا ورودی‌ها q و خروجی‌ها f هستند. پس ماتریس ژاکوبین برابر است با:
</p>
</div>
```

``J = \begin{bmatrix} cos(\theta) & -r \ sin(\theta) \\ sin(\theta) & r \ cos(\theta) \end{bmatrix} = \begin{bmatrix} \frac{\partial x}{\partial r} & \frac{\partial x}{\partial \theta} \\ \frac{\partial y}{\partial r} & \frac{\partial y}{\partial \theta} \end{bmatrix}``

![transfer function](./assets/applied_robotics/transfer_function.png)

```@raw html
<div dir = "rtl">
<h4>
سه کاربرد کلیدی ژاکوبین
</h4>
<ul>
<li>
خطی‌سازی سیستم‌های غیر خطی
</li>
<li>
سینماتیک دیفرانسیلی در رباتیک
</li>
<li>
الگوریتم‌های بهینه‌سازی عددی
</li>
</ul>
<h3>
تعیین سرعت‌ها
</h3>
</div>
```

``\left\{ \begin{array}{l} A_x = L_1 cos(\theta_1) + L_2 cos(\theta_1 + \theta_2) \\ A_y = L_1 sin(\theta_1) + L_2 sin(\theta_1 + \theta_2) \end{array} \right.``

``\left\{ \begin{array}{l} \dot{A}_x = -L_1 \dot{\theta}_1 sin(\theta_1) - L_2 (\dot{\theta}_1 + \dot{\theta}_2) sin(\theta_1 + \theta_2) \\ \dot{A}_y = L_1 \dot{\theta}_1 cos(\theta_1) + L_2 (\dot{\theta}_1 + \dot{\theta}_2) cos(\theta_1 + \theta_2) \end{array} \right.``

``\left\{ \begin{array}{l} \dot{A}_x = (-L_1 sin(\theta_1) - L_2 sin(\theta_1 + \theta_2)) \dot{\theta}_1 + (-L_2 sin(\theta_1 + \theta_2)) \dot{\theta}_2 \\ \dot{A}_y = (L_1 cos(\theta_1) + L_2 cos(\theta_1 + \theta_2)) \dot{\theta}_1 + (L_2 cos(\theta_1 + \theta_2)) \dot{\theta}_2 \end{array} \right.``

``\dot{A} = J \dot{\theta} = \begin{bmatrix} \dot{A}_x \\ \dot{A}_y \end{bmatrix} = \begin{bmatrix} -L_1 sin(\theta_1) - L_2 sin(\theta_1 + \theta_2) & -L_2 sin(\theta_1 + \theta_2) \\ L_1 cos(\theta_1) + L_2 cos(\theta_1 + \theta_2) & L_2 cos(\theta_1 + \theta_2) \end{bmatrix} \begin{bmatrix} \dot{\theta}_1 \\ \dot{\theta}_2 \end{bmatrix}``

``\dot{\theta} = J^{-1} \dot{A}``

![inverse jacobian](./assets/applied_robotics/inverse_jacobian.png)

```@raw html
<div dir = "rtl">
<h4>
وارون ماتریس ۲ در ۲
</h4>
</div>
```

``R = \begin{bmatrix} a & b \\ c & d \end{bmatrix}``

``R^{-1} = \frac{1}{det(R)} \begin{bmatrix} -a & c \\ b & -d \end{bmatrix}``

``det(R) = a \ d - b \ c``

```@raw html
<div dir = "rtl">
<p>
ماتریس ژاکوبین تابعی از زاویه‌های تتا یک و تتا دو است. رابطه‌ی بین نیروی وارد بر مفاصل و موقعیت، سرعت و شتاب، توسط دینامیک تعریف می‌شود.
</p>
</div>
```

![dynamics](./assets/applied_robotics/dynamics.png)

![inverse dynamics](./assets/applied_robotics/inverse_dynamics.png)

```@raw html
<div dir = "rtl">
<h2>
تبدیل‌های همگن
</h2>
<p>
بیان بردار موقعیت نقطه A بر حسب زاویه‌های تتا ۱ و تتا ۲ را سینماتیک گوییم که ریاضیات برداری برای به دست آوردن معادلات سینماتیک کمک می‌کند. تبدیل‌های همگن نقش موثری در محاسبات سینماتیک دارد.
</p>
</div>
```

![coordinate system](./assets/applied_robotics/coordinate_system.png)

```@raw html
<div dir = "rtl">
<h2>
دوران
</h2>
<p>
دستگاه مختصات ایکس صفر ایگرگ صفر و زد صفر یا 0 را در نظر بگیرید. نقطه‌ی p در این دستگاه به صورت زیر تعریف می‌شود:
</p>
</div>
```

``p = p_{x_0} \cdot i_0 + p_{y_0} \cdot j_0 + p_{z_0} \cdot k_0``

```@raw html
<div dir = "rtl">
<p>
نقطه‌ی p در دستگاه ۱ به صورت زیر تعریف می‌شود:
</p>
</div>
```

``p = p_{x_1} \cdot i_1 + p_{y_1} \cdot j_1 + p_{z_1} \cdot k_1``

![rotation](./assets/applied_robotics/rotation.png)

``\left\{ \begin{array}{l} p_{x_0} = i_0 (p_{x_1} \cdot i_1 + p_{y_1} \cdot j_1 + p_{z_1} \cdot k_1) \\ p_{y_0} = j_0 (p_{x_1} \cdot i_1 + p_{y_1} \cdot j_1 + p_{z_1} \cdot k_1) \\ p_{z_0} = k_0 (p_{x_1} \cdot i_1 + p_{y_1} \cdot j_1 + p_{z_1} \cdot k_1) \end{array} \right.``


``\begin{bmatrix} p_{x_0} \\ p_{y_0} \\ p_{z_0} \end{bmatrix} = \begin{bmatrix} i_0 \cdot i_1 & i_0 \cdot j_1 & \cdot i_0 \cdot k_1 \\ j_0 \cdot i_1 & j_0 \cdot j_1 & j_0 \cdot k_1 \\ k_0 \cdot i_1 & k_0 \cdot j_1 & k_0 \cdot k_1 \end{bmatrix} \begin{bmatrix} p_{x_1} \\ p_{y_1} \\ p_{z_1} \end{bmatrix}``

```@raw html
<div dir = "rtl">
<p>
ماتریس دوران:
</p>
</div>
```

``R_0^1``

```@raw html
<div dir = "rtl">
<p>
تبدیل دستگاه یک به دستگاه صفر، یعنی ماتریس R (پایین صفر بالا یک) بردار p یک را به بردار p صفر تبدیل می‌کند و این یک تبدیل همگن است.
</p>
</div>
```

``p_0 = R_0^1 p_1``

```@raw html
<div dir = "rtl">
<p>
ماتریس R (پایین یک بالا صفر) بردار p صفر را به بردار p یک تبدیل می‌کند.
</p>
</div>
```

``p_1 = (R_0^1)^{-1} p_0 = R_1^0 p_0``

``R_1^0 = \begin{bmatrix} i_0 \cdot i_1 & j_0 \cdot i_1 & k_0 \cdot i_1 \\ i_0 \cdot j_1 & j_0 \cdot j_1 & k_0 \cdot j_1 \\ i_0 \cdot k_1 & j_0 \cdot k_1 & k_0 \cdot k_1 \end{bmatrix} = (R_0^1)^T``

```@raw html
<div dir = "rtl">
<p>
در رابطه‌ی زیر حرف I بیانگر ماتریس همانی یا ماتریس یکه است:
</p>
</div>
```

``p_0 = R_0^1 \cdot R_1^0 \cdot p_0 \longrightarrow R_0^1 \cdot R_1^0 = I``

``\frac{p_0}{p_0} = I``

``p_0 = {R_1^0}^T \cdot p_1 = R_0^1 \cdot p_1``

![2D rotation](./assets/applied_robotics/2d_rotation.png)

```@raw html
<div dir = "rtl">
<p>
ماتریس دوران در صفحه‌ی ایکس-ایگرگ حول مبدا مختصات در جهت خلاف عقریه‌های ساعت به اندازه‌ی زاویه‌ی تتا به صورت زیر تعریف می‌شود.
</p>
</div>
```

``\begin{bmatrix} x_1 \\ y_1 \end{bmatrix} = \begin{bmatrix} cos(\theta) & -sin(\theta) \\ sin(\theta) & cos(\theta) \end{bmatrix} \begin{bmatrix} x_0 \\ y_0 \end{bmatrix}``

![rotation about axes](./assets/applied_robotics/rotation_about_axes.png)

```@raw html
<div dir = "rtl">
<p>
ماتریس دوران در صفحه‌ی ایکس-ایگرگ-زد حول محور x در جهت قانون دست راست (ضرب از سمت چپ Rx) به اندازه‌ی زاویه‌ی تتا به صورت زیر تعریف می‌شود.
</p>
</div>
```

``R_x(\theta) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & cos(\theta) & -sin(\theta) \\ 0 & sin(\theta) & cos(\theta) \end{bmatrix}``

```@raw html
<div dir = "rtl">
<p>
ماتریس دوران در صفحه‌ی ایکس-ایگرگ-زد حول محور y در جهت قانون دست راست به اندازه‌ی زاویه‌ی بتا به صورت زیر تعریف می‌شود.
</p>
</div>
```

``R_y(\beta) = \begin{bmatrix} cos(\beta) & 0 & sin(\beta) \\ 0 & 1 & 0 \\ -sin(\beta) & 0 & cos(\beta) \end{bmatrix}``

```@raw html
<div dir = "rtl">
<p>
ماتریس دوران در صفحه‌ی ایکس-ایگرگ-زد حول محور z (به وسیله‌ی قانون دست راست) به اندازه‌ی زاویه‌ی آلفا به صورت زیر تعریف می‌شود.
</p>
</div>
```

``R_z(\alpha) = \begin{bmatrix} cos(\alpha) & -sin(\alpha) & 0 \\ sin(\alpha) & cos(\alpha) & 0 \\ 0 & 0 & 1 \end{bmatrix}``

```@raw html
<div dir = "rtl">
<h4>
دوران پی در پی
</h4>
</div>
```

``R_x(\theta) R_x(-\theta) = I``

``R_x(\theta_1) R_x(\theta_2) = R_x(\theta_1 + \theta_2)``

``R_x(\theta) R_y(\beta) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & cos(\theta) & -sin(\theta) \\ 0 & sin(\theta) & cos(\theta) \end{bmatrix} \begin{bmatrix} cos(\beta) & 0 & sin(\beta) \\ 0 & 1 & 0 \\ -sin(\beta) & 0 & cos(\beta) \end{bmatrix} = \begin{bmatrix} cos(\beta) & 0 & sin(\beta) \\ sin(\beta) sin(\theta) & cos(\theta) & -cos(\beta) sin(\theta) \\ -sin(\beta) cos(\theta) & sin(\theta) & cos(\beta) cos(\theta) \end{bmatrix}``

``R_y(\beta) R_x(\theta) = \begin{bmatrix} cos(\beta) & 0 & sin(\beta) \\ 0 & 1 & 0 \\ -sin(\beta) & 0 & cos(\beta) \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ 0 & cos(\theta) & -sin(\theta) \\ 0 & sin(\theta) & cos(\theta) \end{bmatrix} = \begin{bmatrix} cos(\beta) & sin(\beta) sin(\theta) & sin(\beta) cos(\theta) \\ 0 & cos(\theta) & -sin(\theta) \\ -sin(\beta) & cos(\beta) sin(\theta) & cos(\beta) cos(\theta) \end{bmatrix}``

``R_x(\theta) R_y(\beta) R_z(\alpha) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & cos(\theta) & -sin(\theta) \\ 0 & sin(\theta) & cos(\theta) \end{bmatrix} \begin{bmatrix} cos(\beta) & 0 & sin(\beta) \\ 0 & 1 & 0 \\ -sin(\beta) & 0 & cos(\beta) \end{bmatrix} \begin{bmatrix} cos(\alpha) & -sin(\alpha) & 0 \\ sin(\alpha) & cos(\alpha) & 0 \\ 0 & 0 & 1 \end{bmatrix} = \begin{bmatrix} cos(\beta) & 0 & sin(\beta) \\ sin(\beta) sin(\theta) & cos(\theta) & -cos(\beta) sin(\theta) \\ -sin(\beta) cos(\theta) & sin(\theta) & cos(\beta) cos(\theta) \end{bmatrix} \begin{bmatrix} cos(\alpha) & -sin(\alpha) & 0 \\ sin(\alpha) & cos(\alpha) & 0 \\ 0 & 0 & 1 \end{bmatrix} = \begin{bmatrix} cos(\beta) cos(\alpha) & -cos(\beta) sin(\alpha) & sin(\beta) \\ sin(\beta) sin(\theta) cos(\alpha) + cos(\theta) sin(\alpha) & -sin(\beta) sin(\theta) sin(\alpha) + cos(\theta) cos(\alpha) & -cos(\beta) sin(\theta) \\ -sin(\beta) cos(\theta) cos(\alpha) + sin(\theta) sin(\alpha) & sin(\beta) cos(\theta) sin(\alpha) + sin(\theta) cos(\alpha) & cos(\beta) cos(\theta) \end{bmatrix}``

```@raw html
<div dir = "rtl">
<p>
وقتی که نقطه‌ی p دو را با یک دوران به نقطه p یک تبدیل می‌کنیم، و سپس با دوران دیگری به نقطه‌ی p صفر تبدیل می‌کنیم، دوران پی در پی به شکل زیر زیر حاصل می‌شود:
</p>
<p>
دوران اول: ماتریس R (یک پایین دو بالا)، دستگاه دو نسبت به دستگاه یک دوران یافت.
</p>
</div>
```

``p_1 = R_1^2 p_2``

```@raw html
<div dir = "rtl">
<p>
دوران دوم: ماتریس R (صفر پایین یک بالا)، دستگاه یک نسبت به دستگاه صفر دوران یافت.
</p>
</div>
```

``p_0 = R_0^1 p_1``

```@raw html
<div dir = "rtl">
<p>
در نتیجه دستگاه دو نسبت به دستگاه صفر دوران یافت.
</p>
</div>
```

``\left\{ \begin{array}{l} p_0 = R_0^1 R_1^2 p_2 \\ p_0 = R_0^2 p_2 \end{array} \right. \longrightarrow R_0^2 = R_0^1 R_1^2``

``R_x(\theta) R_x(-\theta) R_y(\beta) R_x(\theta) = R_y(\beta) R_x(\theta)``

![rotation about an axis](./assets/applied_robotics/rotation_about_axis.png)

```@raw html
<div dir = "rtl">
<h4>
دوران حول بردار a با زاویه تتا
</h4>
</div>
```

``R_{a, \theta} = R_{z,\alpha} R_{y, \theta} R_{z, \theta} R_{y, -\beta} R_{y, -\theta}``

```@raw html
<div dir = "rtl">
<p>
زاویه‌های آلفا و بتا را بر حسب بردار a مشخص کنید. اگر بزرگی بردار a برابر با یک باشد:
</p>
</div>
```

``|a| = 1 \longrightarrow a_z = cos(\beta), \ a_y = sin(\beta) sin(\alpha), \ a_x = sin(\beta) cos(\alpha)``

``tan(\alpha) = \frac{a_y}{a_x} \longrightarrow \alpha = tan^{-1} (\frac{a_y}{a_x})``

``\beta = cos^{-1}(a_z)``

```@raw html
<div dir = "rtl">
<p>
ماتریس دوران معادل به صورت زیر به دست می‌آید:
</p>
</div>
```

``R_{a, \theta} = R_{z, \alpha} R_{y, \beta} R_{z, \theta} R_{y, -\beta} R_{z, -\alpha}``

``R = \begin{bmatrix} k_x^2 (1 - cos(\theta)) + cos(\theta) & k_x k_y (1 - cos(\theta)) - k_z sin(\theta) & k_x k_z (1 - cos(\theta)) + k_y sin(\theta) \\ k_x k_y (1 - cos(\theta)) + k_z sin(\theta) & k_y^2 (1 - cos(\theta)) + cos(\theta) & k_y k_z (1 - cos(\theta)) - k_x sin(\theta) \\ k_x k_z (1 - cos(\theta)) - k_y sin(\theta) & k_y k_z (1 - cos(\theta)) + k_x sin(\theta) & k_z^2 (1 - cos(\theta)) + cos(\theta) \end{bmatrix}``

``a = \begin{bmatrix} k_x \\ k_y \\ k_z \end{bmatrix}``

```@raw html
<div dir = "rtl">
<h4>
محور دوران و زاویه دوران چگونه به دست می‌آید؟
</h4>
<p>
چنانچه ماتریس دوران به صورت عددی داده شود:
</p>
</div>
```

``R = \begin{bmatrix} R_{11} & R_{12} & R_{13} \\ R_{21} & R_{22} & R_{23} \\ R_{31} & R_{32} & R_{33} \end{bmatrix}``

``\left\{ \begin{array}{l} R_{11} + R_{22} + R_{33} = (1 - cos(\theta)) (k_x^2 + k_y^2 + k_z^2) + 3 cos(\theta) = 1 + 2 cos(\theta) \\ k_x^2 + k_y^2 + k_z^2 = 1  \end{array} \right.``

``R_{11} + R_{22} + R_{33} = 1 + 2 cos(\theta)``

``cos(\theta) = \frac{R_{11} + R_{22} + R_{33} - 1}{2} \longrightarrow \theta``

``\left\{ \begin{array}{l} R_{32} - R_{23} = 2 k_x sin(\theta) \longrightarrow k_x = \frac{R_{32} - R_{23}}{2 sin(\theta)} \\ R_{13} - R_{31} = 2 k_y sin(\theta) \longrightarrow k_y = \frac{R_{13} - R_{31}}{2 sin(\theta)} \\ R_{21} - R_{12} = 2 k_z sin(\theta) \longrightarrow k_z = \frac{R_{21} - R_{12}}{2 sin(\theta)} \end{array} \right.``

``sin(\theta) = \sqrt{1 - cos^2(\theta)}``

``a = \begin{bmatrix} k_x \\ k_y \\ k_z \end{bmatrix} = \begin{bmatrix} \frac{R_{32} - R_{23}}{2 sin(\theta)} \\ \frac{R_{13} - R_{31}}{2 sin(\theta)} \\ \frac{R_{21} - R_{12}}{2 sin(\theta)} \end{bmatrix} = \frac{1}{2 sin(\theta)} \begin{bmatrix} R_{32} - R_{23} \\ R_{13} - R_{31} \\ R_{21} - R_{12} \end{bmatrix}``

```@raw html
<div dir = "rtl">
<h4>
تمرین
</h4>
<p>
دوران در ماتریس زیر را به دست آورید.
</p>
</div>
```

``R = \begin{bmatrix} 1 & 0 & 0 \\ 0 & \frac{\sqrt{3}}{2} & -\frac{1}{2} \\ 0 & \frac{1}{2} & \frac{\sqrt3}{2} \end{bmatrix}``

```@raw html
<div dir = "rtl">
<p>
حل:
</p>
</div>
```

``cos(\theta) = \frac{1 + \frac{\sqrt{3}}{2} + \frac{\sqrt{3}}{2} - 1}{2} = \frac{\sqrt{3}}{2}``

``\theta = acos(\frac{\sqrt{3}}{2}) = \frac{\pi}{6}``

``sin(\theta) = sin(\frac{\pi}{6}) = \frac{1}{2}``

``a = \begin{bmatrix} \frac{\frac{1}{2} - (-\frac{1}{2})}{2 sin(\frac{\pi}{6})} \\ \frac{0 - 0}{\frac{1}{2}} \\ \frac{0 - 0}{\frac{1}{2}} \end{bmatrix} = \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix}``

![translation](./assets/applied_robotics/translation.jpeg)

```@raw html
<div dir = "rtl">
<h3>
انتقال
</h3>
<p>
در انتقال مبدا دستگاه مختصات جا‌به‌جا می‌شود، و محورها بدون تغییر خواهند بود.
</p>
<p>
انتقال اول:
</p>
</div>
```

``(1) \ \ p_0 = d_0^1 + p_1``

```@raw html
<div dir = "rtl">
<p>
انتقال اول:
</p>
</div>
```

``(2) \ \ p_1 = d_1^2 + p_2``

```@raw html
<div dir = "rtl">
<p>
انتقال اول و دوم:
</p>
</div>
```

``(1)(2) \longrightarrow p_0 = d_1^2 + p_2 = d_0^1 + d_1^2 + p_2``

![translation and rotation](./assets/applied_robotics/translation_and_rotation.jpeg)

```@raw html
<div dir = "rtl">
<p>
تبدیل شامل انتقال و دوران:
</p>
</div>
```

``d_0^2 = d_0^1 + R_0^1 p``

```@raw html
<div dir = "rtl">
<p>
فقط دوران:
</p>
</div>
```

``p_0 = d_0^1 + R_0^1 p_1``

```@raw html
<div dir = "rtl">
<p>
فقط انتقال:
</p>
</div>
```

``R_0^1 = I``

``p_0 = d_0^1 + p_1``

``\begin{bmatrix} p_0 \\ 1 \end{bmatrix} = \begin{bmatrix} R_0^1 & d_0^1 \\ \cdots & 1 \end{bmatrix} \begin{bmatrix} p_1 \\ 1 \end{bmatrix}``

``p_0^1 = \begin{bmatrix} R_0^1 & d_0^1 \\ \cdots & 1 \end{bmatrix}``

```@raw html
<div dir = "rtl">
<p>
دو انتقال پی‌در‌پی:
</p>
</div>
```