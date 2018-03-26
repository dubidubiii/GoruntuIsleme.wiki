#include "mainwindow.h"
#include "ui_mainwindow.h"
#include "QFileDialog"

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

void MainWindow::on_actionOpen_triggered(void)
{
    QString fileName = QFileDialog::getOpenFileName(this,
        tr("Open Image"), "/", tr("Image Files (*.png *.jpg *.bmp *.jpeg)"));

    im1.load(fileName);
    pix1=QPixmap::fromImage(im1);
    sahne1.addPixmap(pix1);

    ui->graphicsView->setScene(&sahne1);
}

void MainWindow::on_pushButton_clicked()
{
    int genislik = im1.size().width();
    int yukseklik = im1.size().height();

    im2 = im1;
    QColor c;

    for (int i=0; i<genislik; i++)
    {

        for (int j=0; j<yukseklik; j++)
        {

            c = im1.pixelColor(i,j);

            im2.setPixelColor(i,j,c);
        }
    }
    pix2 = QPixmap::fromImage(im2);
    sahne2.addPixmap(pix2);

    ui->graphicsView_2->setScene(&sahne2);


}


void MainWindow::on_horizontalSlider_threshold_valueChanged(int value)
{
    int genislik = im1.size().width();
    int yukseklik = im1.size().height();
    int grayscale;

    im2 = im1;
    QColor c;

    for (int i=0; i<genislik; i++)
    {

        for (int j=0; j<yukseklik; j++)
        {

            c = im1.pixelColor(i,j);



            grayscale=(c.red()+c.green()+c.blue()) /3;

            if (grayscale > value)
            {
                c.setRed(255);
                c.setGreen(255);
                c.setBlue(255);
            }
            else
            {
                c.setRed(0);
                c.setGreen(0);
                c.setBlue(0);
            }

            im2.setPixelColor(i,j,c);
        }
    }
    pix2 = QPixmap::fromImage(im2);
    sahne2.clear();

    sahne2.addPixmap(pix2);

    ui->graphicsView_2->setScene(&sahne2);
}

void MainWindow::on_pushButton_renk_degistir_clicked()
{
    int genislik = im1.size().width();
    int yukseklik = im1.size().height();
    int swap;

    im2 = im1;
    QColor c;

    for (int i=0; i<genislik; i++)
    {

        for (int j=0; j<yukseklik; j++)
        {

            c = im1.pixelColor(i,j);

            swap = c.green();
            c.setGreen(c.blue());
            c.setBlue(swap);


            im2.setPixelColor(i,j,c);
        }
    }
    pix2 = QPixmap::fromImage(im2);
    sahne2.addPixmap(pix2);

    ui->graphicsView_2->setScene(&sahne2);

}
