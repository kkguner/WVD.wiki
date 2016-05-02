close all;
clear all;
%sig1 = zeros(1024,1);

xn_re_regarray_latched=load('D:\Projeler\Projeler_SVN_sync\LPI_Waveforms_FPGA\xn_re_regarray_latched.txt');
xn_re_series=load('D:\Projeler\Projeler_SVN_sync\LPI_Waveforms_FPGA\xn_re_file.txt');

% sig1(1)=8020; %xn_latched(0)
% sig1(2)=7655; %xn_latched(1)  
% sig1(3)=7093; %xn_latched(2)
% sig1(4)=6343; %xn_latched(3)
% 
% sig1(1021)=-7847; %xn_latched(1020)
% sig1(1022)=-4859; %xn_latched(1021)
% sig1(1023)=4579; %xn_latched(1022)
% sig1(1024)=7934; %xn_latched(1023)
SinusAmplitude=2047;%1023;%2047;% 12 bit cozunurluk icin 2047 olunca 0dB SNR olur.
noise=SinusAmplitude*randn(length(xn_re_regarray_latched),1);

%sig1=xn_re_regarray_latched;
sig1=xn_re_regarray_latched+noise;
sig1ups=zeros(256,1);

for idxsample=1:128
    sig1ups(2*idxsample-1:2*idxsample)=sig1(idxsample); %Tekil ornekler gercek ornekler
end
sig=sig1ups;

x1 = sig;
x2 = circshift(flipud(sig),1); %Burada +1 ile örnekler sağa kayıyor. Yani 1. örnek 0, 2. örnek ise eski 1. örnek oluyor. 
x2(1)=0;

out=x1.*x2;
out_vhdl=floor(out/(2^12));
outvhdl_yanlis=circshift(out_vhdl,1);
outvhdl_yanlis(1)=0;

out_vhdl_fftshifted=fftshift(out_vhdl);

wigX1 = (fft(out_vhdl));
wigX1_kaymis = (fft(outvhdl_yanlis));
wigX1_fftshifted = (fft(out_vhdl_fftshifted));

figure;
plot(real(wigX1));
title('wigX1');
figure;
plot(real(wigX1_kaymis));
title('wigX1 kaymis');
figure;
plot(real(wigX1_fftshifted));
title('wigX1 fftshifted');

figure;
t = linspace(-50,50,1024);
y = sinc(5*t);
plot(t,y);
xlabel('Time (sec)');ylabel('Amplitude'); title('Sinc Function')


fs=(245.76/2)*1e6;%100e6;
fft_size_N=2048;
NumberOfFFTCores=16;
NumberOfFFTBlocks=(fft_size_N/2);
%fbwf=8.3e6;%bir frame icin bandwidth
t_wave_calc_t_fpga=8e-9;
DeltaF_fpga=20e6;
fif_fpga=12.5e6;

t_one_frame_fpga=(fft_size_N/2)*t_wave_calc_t_fpga;
fb_fpga=fif_fpga-DeltaF_fpga/2;%2.5e6;%başlangıc frekansı
tm_fpga=((fft_size_N/2)/2) * ((fft_size_N/2)/NumberOfFFTCores) * t_wave_calc_t_fpga; %100e-6;
fbwf_fpga=(t_one_frame_fpga*DeltaF_fpga)/tm_fpga; %bir frame icin bandwidth
fftblock_no_fpga=0:1:NumberOfFFTBlocks/2-1;
%fc_first_core=fb+fbwf_fpga/2;%7.5e6; %ilk frame icin merkez frekans
fends_fpga=fb_fpga+fbwf_fpga+(fbwf_fpga/NumberOfFFTCores)*fftblock_no_fpga';%latch anındaki frekans
fcs_fpga=fends_fpga-fbwf_fpga/2;
%fc=4.858e6; % 16. fft core icin ilk xk sonucundaki max degerin oldugu frekans
fcbins_fpga=round(((fft_size_N/2-1)/(fs/2))*fcs_fpga) %Modelsim grafiklerinde 1 eksik degerler olusuyor. Burada 55 icin Modelsimde 54.

modelsim_fcbin=156;
modelsimfc=modelsim_fcbin/(((fft_size_N-1)/2)/(fs/2))

%Asagidaki degerler ile modelsimde fcbin=111 oluyor ve imajinel bileşen 0 oluyor. Ancak real bileşenin max değeri negatif oluyor.
% constant DeltaF: real:=20.0e+6;
% constant tm: real:=100.0e-6;
% constant fif: real:=12.5e+6;
% constant	clk_ext_period							: time:=4.069 ns;
% constant adc_ts_cnt_max 						: natural :=1;
