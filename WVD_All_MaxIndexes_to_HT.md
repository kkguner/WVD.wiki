close all;
clear all;

NoofSamples=128;%1024;
FFTsize=2*NoofSamples;
NoofFFTBlocks=128;%1024;
TotalFilestobeRead=14;
WVD_and_HT_file_to_display=0;
MultiEqualMaxes_idx=0;
MultiEqualMaxes=zeros(TotalFilestobeRead,1);

fs=(250/2)*1e6;%100e6;
fft_size_N=256;
NumberOfFFTCores=4;
NumberOfFFTBlocks=(fft_size_N/2);
%fbwf=8.3e6;%bir frame icin bandwidth
t_wave_calc_t_fpga=8e-9;
DeltaF_fpga=20e6;
fif_fpga=12.5e6;
adc_sample_cnt_for_nextFFT_SRload_max=((fft_size_N/2)/NumberOfFFTCores);%1024 fftblock ve 16 core icin 64, 256 fft block ve 4 core icin 32
BW_BandWidth_Hz=zeros(TotalFilestobeRead,1);
Tm_Modulation_Time_from_Timeidxdiff=zeros(TotalFilestobeRead,1);
MaxTheta_MaxRhoIdx_all=zeros(TotalFilestobeRead,1);
MaxTheta_Max2RhoIdx_all=zeros(TotalFilestobeRead,1);
FPGA_WVD_MaxIndexes_latched_total=zeros(TotalFilestobeRead,1);
FPGA_WVD_MaxIndexes_latched_avg=zeros(TotalFilestobeRead,1);
Fc_center_freq=zeros(TotalFilestobeRead,1);

for WVD_and_HT_file_count=0:TotalFilestobeRead-1
    %WVD_and_HT_file_count=0;
    %% Asagisi FPGA ile hesaplanan WVD MaxIndexes degerlerini Matlab ile cizdiriyor
    FPGA_WVD_All_MaxIndexes_col=load(['D:\Projeler\Projeler_SVN_sync\LPI_Waveforms_FPGA\WVD_All_MaxIndexes_to_Matlab_' num2str(WVD_and_HT_file_count) '.txt']);
    FPGA_WVD_All_MaxIndexes=FPGA_WVD_All_MaxIndexes_col';
    FPGA_WVD_image_maxpoints=zeros(FFTsize/2,NoofFFTBlocks);
    
    for fftblockidx=1:NoofFFTBlocks
        FPGA_WVD_image_maxpoints(FPGA_WVD_All_MaxIndexes(fftblockidx),fftblockidx)=1;
        FPGA_WVD_MaxIndexes_latched_total(WVD_and_HT_file_count+1)=FPGA_WVD_MaxIndexes_latched_total(WVD_and_HT_file_count+1)+FPGA_WVD_All_MaxIndexes(fftblockidx);
    end
    FPGA_WVD_MaxIndexes_latched_avg(WVD_and_HT_file_count+1)=FPGA_WVD_MaxIndexes_latched_total(WVD_and_HT_file_count+1)/NumberOfFFTBlocks;
    %Fc_center_freq(WVD_and_HT_file_count+1)=FPGA_WVD_MaxIndexes_latched_avg(WVD_and_HT_file_count+1)*((fs/2)/((fft_size_N/2)-1));
    Fc_center_freq(WVD_and_HT_file_count+1)=FPGA_WVD_MaxIndexes_latched_avg(WVD_and_HT_file_count+1)*((fs/2)/((fft_size_N/2)));
    
%Buralara bir yere fc (merkez frekansı) hesaplayacak bir kod yazılmalı
%Örneğin Max'lar icindeki 3 tane yakın en küçük ve 3 tane yakın en büyük ortası olabilir
    if WVD_and_HT_file_count==WVD_and_HT_file_to_display
        figure;
        plot(FPGA_WVD_All_MaxIndexes);
        %title(['FPGA WVD All MaxIndexes ' num2str(WVD_and_HT_file_count)]);
        title('FPGA icinde üretilen WVD imgesinin sütunsal maksimum değerleri');%
        xlim([0 NoofFFTBlocks]);
        ylim([0 FFTsize/2]);
        ylabel('WVD imgesindeki frekans indeksi');
        xlabel('Zaman (FFT Bloğunun Numarası)');
    end
    % figure;
    % mesh(FPGA_WVD_image_maxpoints);
    % title('FPGA WVD image');

    %% Asagisi FPGA ile hesaplanan HT matrisini matlab'da cizdiriyor
    %FPGA_HT_vectors_to_Matlab=load(['D:\Projeler\Projeler_SVN_sync\LPI_Waveforms_FPGA\HT_vectors_to_Matlab_' num2str(WVD_and_HT_file_count) '.txt']);
    FPGA_HT_vectors_to_Matlab=load(['D:\Projeler\Projeler_SVN_sync\LPI_Waveforms_FPGA\BRAMs_to_Matlab_' num2str(WVD_and_HT_file_count) '.txt']);
    SCFHT_theta_start=-75; %0; %-85;%degree
    SCFHT_theta_end=-15; %359; %-5;%degree
    SCFHT_theta_step=1;%degree
    SCFHT_theta_offset=0; %90;%degree
    SCFHT_maxrho = round(sqrt((FFTsize/2)^2 + NoofFFTBlocks^2));
    %SCFHT_theta_axis = 90+rad2deg(-pi/2:pi/180:pi/2-pi/180);
    SCFHT_theta_axis = SCFHT_theta_start:SCFHT_theta_step:SCFHT_theta_end;
    SCFHT_rho_axis = -SCFHT_maxrho:SCFHT_maxrho-1;
    SCFHT_theta_axis_for_negatives_and_positives=[SCFHT_theta_axis -fliplr(SCFHT_theta_axis)];
    if WVD_and_HT_file_count==WVD_and_HT_file_to_display
%         figure;
%         %mesh(HT_vectors_to_Matlab);
%         mesh(SCFHT_theta_axis, SCFHT_rho_axis, FPGA_HT_vectors_to_Matlab(:, 1:length(SCFHT_theta_axis)));
%         title(['FPGA HT vectors to Matlab ' num2str(WVD_and_HT_file_count) ' at negative degrees']);
%         figure;
%         %mesh(HT_vectors_to_Matlab);
%         mesh(-SCFHT_theta_axis, SCFHT_rho_axis, FPGA_HT_vectors_to_Matlab(:, length(SCFHT_theta_axis)+1:end));
%         title(['FPGA HT vectors to Matlab ' num2str(WVD_and_HT_file_count) ' at positive degrees']);
        figure;
        %mesh(HT_vectors_to_Matlab);
        mesh(SCFHT_theta_axis_for_negatives_and_positives, SCFHT_rho_axis, FPGA_HT_vectors_to_Matlab);
        %title(['FPGA icinde üretilen HD değerleri' num2str(WVD_and_HT_file_count) ' at all degrees']);
        title('FPGA icinde üretilen HD imgesi');%
        ylabel('Rho');
        xlabel('Theta');
        view(-35,20);
    end

    % theta=(180/pi)*atan((62-1)/(45-6)) %  32.5926 derece 256 lık fft icin
    % alpha=(180/pi)*atan((45-6)/(62-1)) %  32.5926 derece 256 lık fft icin
    % Ramp1DikUzaklik=6*cos(alpha*pi/180)
    % RampsAraUzaklik=(65-1)*sin(alpha*pi/180)
    % Ramp2DikUzaklik=RampsAraUzaklik-Ramp1DikUzaklik

    SCFHT_max=max(max(FPGA_HT_vectors_to_Matlab));
    [SCFHT_max_row,SCFHT_max_col]=find(FPGA_HT_vectors_to_Matlab==SCFHT_max);
    [sizey_col, sizex_col]=size(SCFHT_max_col);
    if sizey_col>1
        MultiEqualMaxes_idx=MultiEqualMaxes_idx+1;
        MultiEqualMaxes(WVD_and_HT_file_count+1,1)=1;
        %second_max_value = max(A(A~=max(A)))
        
%        [SCFHT_max2_row,SCFHT_max2_col] = max(FPGA_HT_vectors_to_Matlab((FPGA_HT_vectors_to_Matlab~=SCFHT_max),SCFHT_max_col));
        Max2Val=0;
        for idx_for_Max2Val_temp=1:sizey_col
            TempMaxTheta_rhos=FPGA_HT_vectors_to_Matlab(:,SCFHT_max_col(idx_for_Max2Val_temp));
            %figure;
            %plot(TempMaxTheta_rhos);
            TempMax2Val=0;
            for rho_idx=1:SCFHT_maxrho*2 % Burası Max degerin hemen yan rho'sunda Max2  varsa onu kabul etmemek icin
                if TempMaxTheta_rhos(rho_idx) ~= SCFHT_max && TempMaxTheta_rhos(rho_idx)>TempMax2Val
                    if rho_idx>(SCFHT_max_row(idx_for_Max2Val_temp)+1) || rho_idx<(SCFHT_max_row(idx_for_Max2Val_temp)-1)
                        TempMax2Val=TempMaxTheta_rhos(rho_idx);
                        TempMax2_idx=rho_idx;
                    end
                end
            end
            %TempMax2Val=max(TempMaxTheta_rhos(TempMaxTheta_rhos~=max(SCFHT_max)));          
            if TempMax2Val>Max2Val
                Max2Val=TempMax2Val;
                idx_for_Max2Val=idx_for_Max2Val_temp;
            end
        end
        SCFHT_max_theta=SCFHT_max_col(idx_for_Max2Val)+SCFHT_theta_start-1; % idx: 6 ve 11 yani theta: -69 ve -64 bulundu : Fc_10MHz BW_6Mhz TekRampalı Real Sinyal İçin 64 FFT binli WVD
    else
        idx_for_Max2Val=1;
        TempMaxTheta_rhos=FPGA_HT_vectors_to_Matlab(:,SCFHT_max_col(idx_for_Max2Val));
        TempMax2Val=0;
        for rho_idx=1:SCFHT_maxrho*2 % Burası Max degerin hemen yan rho'sunda Max2  varsa onu kabul etmemek icin
            if TempMaxTheta_rhos(rho_idx) ~= SCFHT_max && TempMaxTheta_rhos(rho_idx)>TempMax2Val
                if rho_idx>(SCFHT_max_row(idx_for_Max2Val)+1) || rho_idx<(SCFHT_max_row(idx_for_Max2Val)-1)
                    TempMax2Val=TempMaxTheta_rhos(rho_idx);
                    TempMax2_idx=rho_idx;
                end
            end
        end
        SCFHT_max_theta=SCFHT_max_col(idx_for_Max2Val)+SCFHT_theta_start-1; % idx: 6 ve 11 yani theta: -69 ve -64 bulundu : Fc_10MHz BW_6Mhz TekRampalı Real Sinyal İçin 64 FFT binli WVD        
    end;
    
    MaxTheta_rhos=FPGA_HT_vectors_to_Matlab(:,SCFHT_max_col(idx_for_Max2Val));
    [MaxTheta_MaxVal, MaxTheta_MaxRhoIdx]=max(MaxTheta_rhos);
    MaxTheta_Max2Val=TempMax2Val;
    MaxTheta_Max2RhoIdx=TempMax2_idx;
    Max1_Max2_rho_diff=abs(MaxTheta_Max2RhoIdx-MaxTheta_MaxRhoIdx);
    BW_BandWidth_idxdiff=abs(Max1_Max2_rho_diff/sin(deg2rad(SCFHT_max_theta)));
    Tm_Modulation_Time_idxdiff=abs(BW_BandWidth_idxdiff*tan(deg2rad(SCFHT_max_theta)));
    
    MaxTheta_MaxRhoIdx_all(WVD_and_HT_file_count+1)=MaxTheta_MaxRhoIdx;
    MaxTheta_Max2RhoIdx_all(WVD_and_HT_file_count+1)=MaxTheta_Max2RhoIdx;
    
    if WVD_and_HT_file_count==WVD_and_HT_file_to_display
        figure;
        plot(FPGA_HT_vectors_to_Matlab(:,SCFHT_max_col(idx_for_Max2Val)));
        %title(['FPGA HT vectors to Matlab at theta= ' num2str(SCFHT_max_theta)]);
        %title(['FPGA içinde üretilen HD imgesindeki maksimum açı \theta_m_a_x= ' num2str(SCFHT_max_theta) ' için değerler']);
        title(['FPGA içinde üretilen HD imgesindeki maksimum açı \theta_m_a_x için değerler']);
        ylabel('HD değerleri');
        xlabel('Rho değerleri');
    end
    if WVD_and_HT_file_count==10
       bekle=1; 
    end
    BW_BandWidth_Hz(WVD_and_HT_file_count+1)=BW_BandWidth_idxdiff*((fs/2)/((fft_size_N/2)-1));
    %Tm_Modulation_Time_from_BW=abs(BW_BandWidth_Hz*tan(deg2rad(SCFHT_max_theta)));
    Tm_Modulation_Time_from_Timeidxdiff(WVD_and_HT_file_count+1)=Tm_Modulation_Time_idxdiff*(1/fs)*adc_sample_cnt_for_nextFFT_SRload_max;
    %Tm2=(BW_BandWidth_idxdiff*(-tan(deg2rad(SCFHT_max_theta)))*64)/256
end
%% Asagisi Matlab ile frekans bin'lerinin degerlerini buluyor
t_one_frame_fpga=(fft_size_N/2)*t_wave_calc_t_fpga;
fb_fpga=fif_fpga-DeltaF_fpga/2;%2.5e6;%başlangıc frekansı
tm_fpga=((fft_size_N/2)/2) * ((fft_size_N/2)/NumberOfFFTCores) * t_wave_calc_t_fpga; %100e-6;
fbwf_fpga=(t_one_frame_fpga*DeltaF_fpga)/tm_fpga; %bir frame icin bandwidth
fftblock_no_fpga=0:1:NumberOfFFTBlocks/2-1;
%fc_first_core=fb+fbwf_fpga/2;%7.5e6; %ilk frame icin merkez frekans
fends_fpga=fb_fpga+fbwf_fpga+(fbwf_fpga/NumberOfFFTCores)*fftblock_no_fpga';%latch anındaki frekans
fcs_fpga=fends_fpga-fbwf_fpga/2;
%fc=4.858e6; % 16. fft core icin ilk xk sonucundaki max degerin oldugu frekans
fcbins_fpga=round(((fft_size_N/2-1)/(fs/2))*fcs_fpga); %Modelsim grafiklerinde 1 eksik degerler olusuyor. Burada 55 icin Modelsimde 54.

%% Modelsimde gorulen degerlerin karsiliklari
% modelsim_fcbin=156;
% modelsimfc=modelsim_fcbin/(((fft_size_N-1)/2)/(fs/2))
modelsim_BW_BandWidth_idxdiff=341845;
modelsim_Tm_Modulation_Time_idxdiff=17065534;
Nodelsim_fraction=2^13;
modelsim_BW_BandWidth_idxdiff=modelsim_BW_BandWidth_idxdiff/Nodelsim_fraction
modelsim_Tm_Modulation_Time_idxdiff=(modelsim_Tm_Modulation_Time_idxdiff/Nodelsim_fraction)/Nodelsim_fraction
