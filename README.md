# EVALUATION-OF-RADAR-RANGE-USING-SCILAB
## Aim
To calculate the maximum range of a radar system using the Radar Range Equation and verify the results through Scilab programming.

## Apparatus Required
1. **Software:** Scilab environment
2. **Hardware:** Personal Computer

---

## Theory
The Radar Range Equation is a fundamental formula used in radar system design to determine the maximum range at which a radar can detect a target. 

### Mathematical Representation
The maximum radar range $R_{\max}$ is given by:

$$R_{\max} = \left( \frac{P_t G_t G_r \lambda^2 \sigma}{(4\pi)^3 P_{\min}} \right)^{\frac{1}{4}}$$

Where:
* $R_{\max}$ : Maximum detectable range of the radar (m)
* $P_t$ : Transmitted power (W)
* $G_t$ : Gain of the transmitting antenna
* $G_r$ : Gain of the receiving antenna
* $\lambda$ : Wavelength of the radar signal (m), calculated as $\lambda = \frac{c}{f}$ (where $c = 3 \times 10^8 \text{ m/s}$)
* $\sigma$ : Radar cross-section of the target ($\text{m}^2$)
* $P_{\min}$ : Minimum detectable signal power of the receiver (W)

---

## Procedure / Algorithm
1. **Set Up the Scilab Environment:** Launch the Scilab workspace/console.
2. **Define Parameters:** Set values for transmitted power ($P_t$), antenna gains ($G_t, G_r$), frequency ($f$), radar cross section ($\sigma$), and minimum power ($P_{\min}$).
3. **Calculate Wavelength:** Convert signal frequency to wavelength using $\lambda = \frac{c}{f}$, where $c = 3 \times 10^8 \text{ m/s}$.
4. **Define Radar Range Equation:** Compute the numerator and denominator using Scilab's built-in math functions and `%pi`.
5. **Calculate Maximum Range:** Evaluate $R_{\max}$ by raising the ratio to the power of $0.25$ (1/4th power).
6. **Execute and Display Results:** Run the Scilab script (`.sce`) to display the maximum radar range in meters and kilometers.

---

## CODE
Pt = 1000;

G = 10;

lambda = 0.03;

sigma = 1;

Pr_min = 1e-10;

R = linspace(100,10000,100);

Pr = (Pt*G^2*lambda^2*sigma)./((4*%pi)^3*R.^4);

Pt_required = (Pr_min*(4*%pi)^3*R.^4)./(G^2*lambda^2*sigma);

Pt_dB = 10*log10(Pt_required);

Pr_dB = 10*log10(Pr);

subplot(2,1,1);

plot(R,Pt_dB,'b',"LineWidth",2);

subplot(2,1,2);

plot(R,Pr_dB,'r',"LineWidth",2);

## TABULATION
<img width="2160" height="3192" alt="WhatsApp Image 2026-12-04 at 11 04 10 AM" src="https://github.com/user-attachments/assets/10d9bbd1-32ca-488e-86c1-3f1328ca4198" />


## OUTPUT
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e82e0acb-8151-44ae-9e56-0e709c9a0dd7" />


## RESULT
Thus, the maximum Range of Radar System using the Radar Range equation is verified.
