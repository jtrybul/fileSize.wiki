using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using System.IO;

namespace WindowsFormsApplication1
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void button1_Click(object sender, EventArgs e)
        {
            FileInfo fileInfo = new FileInfo("file1.txt");
            double size = (int)fileInfo.Length;
            label4.Text = size.ToString();

            FileInfo fileInfo2 = new FileInfo("file2.docx");
            double size2 = (int)fileInfo2.Length;
            label5.Text = size2.ToString();

            label6.Text = (size / size2).ToString();
        }
    }
}
