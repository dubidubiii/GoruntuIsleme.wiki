#include "mainwindow.h"
#include "ui_mainwindow.h"
#include <QFileDialog>
#include <qmessagebox.h>
#include <iostream>
 using namespace std;

MainWindow::MainWindow(QWidget *parent) :
    QMainWindow(parent),
    ui(new Ui::MainWindow)
{
    ui->setupUi(this);
}

MainWindow::~MainWindow()
{
    delete ui;
}

void MainWindow::on_actionSave_triggered(void){
    if(im2.isNull())
        return;

    QString fileName = QFileDialog::getSaveFileName(this,
        tr("Farklı kaydet"), "/", tr("Image Files (*.png *.jpg *.bmp * .jpeg)"));

    im2.save(fileName);
}

void MainWindow::on_actionOpen_triggered(void)
{
    QString fileName = QFileDialog::getOpenFileName(this,
        tr("Open Image"), "/", tr("Image Files (*.png *.jpg *.bmp * .jpeg)"));

    im1.load(fileName);
    //im1=im1.convertToFormat(QImage::Format_Grayscale8);
    pix1 = QPixmap::fromImage(im1);
    sahne1.addPixmap(pix1);
    ui->graphicsView->setScene(&sahne1);
}

void MainWindow::on_pushButton_clicked()
{
    if(im1.isNull() ){
        QMessageBox msgBox;
        msgBox.setText("The image has not been loaded.");
        msgBox.exec();
        return;
    }

    float filtre[3][3];
   // for(int i=0; i<5; i++)
     //   for(int j=0; j<5; j++)
       //     filtre[i][j]=1.0/25.0;
    filtre [0][0]=0.0; filtre[0][1]=-1.0; filtre[0][2]=0.0;
    filtre [1][0]=-1.0;filtre[1][1]=5.0;filtre[1][2]=-1.0;
    filtre [2][0]=0.0;filtre[2][1]=-1.0;filtre[2][2]=0.0;

    for(int i=0; i<3; i++)
        for(int j=0; j<3; j++)
            cout<<filtre[i][j]<<endl;

    int genislik = im1.size().width();
    int yukseklik = im2.size().height();


    im2 = im1;


//    for(int i=1; i<genislik-1; i++ )
//    {
//        for(int j=1; j<yukseklik-1; j++)
//        {
//    for(int i=genislik/3; i<2*genislik/3; i++ )//burada sadece orta kısım filtrelenir
//    {
//        for(int j=yukseklik/3; j<2*yukseklik/3; j++)
//        {
    for(int i=2*genislik/3; i<genislik-1; i++ )//burada sadece sağ üst kısım filtrelenir
    {
        for(int j=1; j<yukseklik/3; j++)
        {
            //float toplam=0.0;
            float top_red=0.0;
            float top_green=0.0;
            float top_blue=0.0;
            for(int ki=-1; ki<=1; ki++){
                for(int kj=-1; kj<=1; kj++){
                //toplam += (255-im1.pixelColor(i+ki,j+kj).black())*filtre[1+ki][1+kj];
                top_red+=im1.pixelColor(i+ki,j+kj).red()*filtre[1+ki][1+kj];
                top_green+=im1.pixelColor(i+ki,j+kj).green()*filtre[1+ki][1+kj];
                top_blue+=im1.pixelColor(i+ki,j+kj).blue()*filtre[1+ki][1+kj];
        }
    }

//            int yeni_pixel = toplam;

//            if(yeni_pixel>255)
//                yeni_pixel=255;
//            else if(yeni_pixel<0)
//                yeni_pixel=0;

            int yeni_pixel_red=top_red;
            if(yeni_pixel_red>255)
                yeni_pixel_red=255;
            else if(yeni_pixel_red<0)
                yeni_pixel_red=0;

            int yeni_pixel_green=top_green;
            if(yeni_pixel_green>255)
                yeni_pixel_green=255;
            else if(yeni_pixel_green<0)
                yeni_pixel_green=0;

            int yeni_pixel_blue=top_blue;
            if(yeni_pixel_blue>255)
                yeni_pixel_blue=255;
            else if(yeni_pixel_blue<0)
                yeni_pixel_blue=0;

            //std::cout<<yeni_pixel<<endl;

            im2.setPixelColor(i,j,QColor(yeni_pixel_red,yeni_pixel_green,yeni_pixel_blue,255));

        }
    }
       pix2 = QPixmap::fromImage(im2);
       sahne2.addPixmap(pix2);
       ui->graphicsView_2->setScene(&sahne2);

}