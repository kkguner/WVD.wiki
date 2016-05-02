%close all;
clear all;

NoofSamples=128;%1024;
FFTsize=2*NoofSamples;
NoofFFTBlocks=NoofSamples;%1024;

FPGA_WVD_All_MaxIndexes_col=load('D:\Projeler\Projeler_SVN_sync\LPI_Waveforms_FPGA\WVD_All_MaxIndexes_to_Matlab_0.txt');
FPGA_WVD_All_MaxIndexes=FPGA_WVD_All_MaxIndexes_col';
FPGA_WVD_image_maxpoints=zeros(FFTsize/2,NoofFFTBlocks);

for fftblockidx=1:NoofFFTBlocks
    FPGA_WVD_image_maxpoints(FPGA_WVD_All_MaxIndexes(fftblockidx),fftblockidx)=1;
end

wd_abs=FPGA_WVD_image_maxpoints;
%wd_abs(1:2,:)=0;

%%
SCFHT_I=zeros(FFTsize/2,NoofFFTBlocks); %Sakın flip yapma yoksa colthreshol satırları karısabilir
%SCFHT_I =flipud(SCFHT_I_du); % asagidan yukari yerine yukaridan asagiya egriler kullanılacak
%Sakın flip yapma yoksa colthreshold satırları karısabilir

%2. Find all the require information for the transformatin. the 'maxrho' is used to find the size of the Hough Matrix
[SCFHT_sy, SCFHT_sx]=size(SCFHT_I);
SCFHT_maxrho = round(sqrt(SCFHT_sy^2 + SCFHT_sx^2));

%3. Preallocate memory for the Hough Matrix. The resolution for both rho and theta are set to one.
SCFHT_theta_start=-165; %0; %-85;%degree
SCFHT_theta_end=-105; %359; %-5;%degree
SCFHT_theta_step=1;%degree
SCFHT_theta_offset=0; %90;%degree
%SCFHT_theta_axis = 90+rad2deg(-pi/2:pi/180:pi/2-pi/180);
SCFHT_theta_axis = SCFHT_theta_start:SCFHT_theta_step:SCFHT_theta_end;
SCFHT_rho_axis = -SCFHT_maxrho:SCFHT_maxrho-1;

SCFHT_HM = zeros(2*SCFHT_maxrho,length(SCFHT_theta_axis));

[WVD_MaxValues, WVD_MaxIndexes]=max(wd_abs);
WVD_MaxIndexes=WVD_MaxIndexes';
if FPGA_WVD_All_MaxIndexes' == WVD_MaxIndexes
    go_on=1;
end;

%4. Performing Hough Transform. Notice the accumulator is located in the inner for loop.
%if ThrType==ThrType_ColumnMax %column thresholding
FPGA_ile_fark=0;
    for idxcol=1:SCFHT_sx
        %for idxrow=1:SCFHT_sy
            %if SCFHT_I(idxrow,idxcol)>=real_S2x_colmax(idxcol) % positive column thresholding
                SCFHT_cnt2 = 1;
                for SCFHT_theta = SCFHT_theta_axis %-pi/2:pi/180:pi/2-pi/180
                    %SCFHT_rho = round(idxcol*cos(deg2rad(SCFHT_theta)) + idxrow*sin(deg2rad(SCFHT_theta)));
                    %SCFHT_rho = round(127*cos(deg2rad(SCFHT_theta)) + 128*sin(deg2rad(SCFHT_theta)));
                    SCFHT_rho_left = (idxcol-1)*cos(deg2rad(SCFHT_theta));
                    SCFHT_rho_right = WVD_MaxIndexes(idxcol)*sin(deg2rad(SCFHT_theta));
                    SCFHT_rho=SCFHT_rho_left+SCFHT_rho_right;
                    %SCFHT_rho_rounded=round(SCFHT_rho);
                    SCFHT_rho_rounded=floor(SCFHT_rho);
                    SCFHT_HM_rho_idx=SCFHT_rho_rounded+SCFHT_maxrho;
                    if SCFHT_HM_rho_idx==153
                        FPGA_ile_fark=FPGA_ile_fark+1;
                    end;
                    %SCFHT_HM_rho_idx+1 yapılıyor cunku diger turlu -SCFHT_maxrho gelmesi durumunda index hatası olusur
                    SCFHT_HM(SCFHT_HM_rho_idx+1,SCFHT_cnt2) = SCFHT_HM(SCFHT_HM_rho_idx+1,SCFHT_cnt2) + 1;
                    SCFHT_cnt2 = SCFHT_cnt2 + 1; %Theta nin bir sonraki cozunurluk adimi icin array indexi
                end
            %end
        %end
    end
%end
    
figure;
%mesh(SCFHT_theta_axis, 0:2*SCFHT_maxrho-1, SCFHT_HM);
mesh(SCFHT_theta_axis, SCFHT_rho_axis, SCFHT_HM);
title('FPGA WVD All MaxIndexes icin Matlab ile hesaplanan HT sonucu');
ylabel('Rho');
xlabel('Theta');
%view(-90,0);
%view(0,0);

SCFHT_max=max(max(SCFHT_HM));
[SCFHT_max_row,SCFHT_max_col]=find(SCFHT_HM==SCFHT_max);
SCFHT_max_theta=SCFHT_max_col+SCFHT_theta_start-1; % idx: 6 ve 11 yani theta: -69 ve -64 bulundu : Fc_10MHz BW_6Mhz TekRampalı Real Sinyal İçin 64 FFT binli WVD
