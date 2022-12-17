import java.util.Scanner;
public class Main {
    public static void main(String[] args) {
        int r,a;
        double pi=3.14,alan;

        Scanner inp=new Scanner(System.in);
                System.out.print("yarıçapı giriniz:");
                r=inp.nextInt();
                System.out.print("açıyı giriniz:");
                a=inp.nextInt();

alan=(pi*(r*r)*a)/360;
        System.out.print("daire diliminin alanı:"+alan);


    }
    }
