# Digital-Signal-Processing--Correlation
## AIM:
To generate discrete auto correlation and cross correlation of signals using MATLAB.
## APPARATUS REQUIRED:
MATLAB R2012.
## ALGORITHM:
Step 1: Open matlab. Write the program.

Step 2: Read the input sequence 1 and input sequence 2 sequence.

Step 3: Perform auto correlation and cross correlation for both the sequences. 

Step 4: Plot the output sequence with x-label and y-label with suitable title.

Step 5: Terminate the program.


## PROGRAM: 
```
% Rithanya D [212224050038]

clc; % clear screen
clear all; % clear screen
close all; % close all figure windows

% input sequence
% X1[n]={6,3.2, 4.2,-5.6,2.8,-3.5,4.5} x2[n]={2,4.4,-2.6,3.1,5.8,-3.5}

% INPUT SIGNAL-1
a=input('enter the starting x(n)');
x=input('Enter the x(n) sequence');
n=a:1:length(x)+a-1;
figure(1)
stem(n,x)

xlabel('Time')
ylabel('Amplitude')
title('Input Signal-1')
% INPUT SIGNAL 2
b=input('enter the starting y(n)');
y=input('Enter the y(n) sequence');
m=input('enter the ending y(n)');
n1=b: 1:length(y)+b-1;

figure(2)
stem(n1,y)
xlabel('Time')
ylabel('Amplitude')
title('Input signal-2')
% DISCRETE AUTO CORRELATED SIGNAL
out1=xcorr(x,x)
n2=a-m:1:length(out1)+a-m-l;
figure(3)
stem(n2,out1)
xlabel('Time')
ylabel('Amplitude')
title('Discrete auto correlated waveform')

% DISCRETE CROSS CORRELATED SIGNAL
Out2=xcorr(x,y);
n3=a-m:1:length(Out2)+a-m-1;
figure(4)

stem(n3,Out2)
xlabel('Time')
ylabel('Amplitude')
title('Discrete cross correlated waveform')
```

## OUTPUT:
<img width="1599" height="945" alt="image" src="https://github.com/user-attachments/assets/7f755f08-ebfb-4ffe-a1d0-d7c182c1abbb" />
<img width="1600" height="943" alt="image" src="https://github.com/user-attachments/assets/6b096724-7870-4884-8b30-f5f66efc11ce" />

## RESULT:

Thus the experiment has been successfully executed.
