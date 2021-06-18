使い方 / How to setup

# 使用前の準備　/ Setup before using
1. Googleアカウントを持っていない場合は開設 / Create your own Google account, if you don't have.
1. このリポジトリ [Shachiku] にあるファイル LogPDF.gs と 2_Shachiku_202101.xlsx をダウンロード。/ Download LogPDF.gs and 2_Shachiku_202101.xlsx in this repository "Shachiku".

# 最初に1度だけ実行 / Procedure at the first time
1. 自分のGoogleアカウントにログイン / Log in to your Google account.
1. Google Drive内に作業用フォルダを作成 (ここではShachikuという名前とする) / Create a working folder and name it (e.g., Shachiku).
1. Shachikuフォルダのリンクを取得しておく。/ Get the URL of the Shachiku folder.
![Link to the Shachiku folder](https://github.com/kamenoseiji/Shachiku/blob/main/images/Screen0.png)
1. Shachikuフォルダに 2_Shachiku_202101.xlsx をアップロード / Upload 2_Shachiku_202101.xlsx
1. 2_Shachiku_202101.xlsxは"報告書ひな形"と"2_Shachiku_202101"の２つのシートを持つことを確認。/ Confirm that 2_Shachiku_202101.xlsx has two sheets, "報告書ひな形" and "2_Shachiku_202101".
![報告書ひな形](https://github.com/kamenoseiji/Shachiku/blob/main/images/Screen4.png)
1. 報告書ひな形のセルI7 (所属・職), I8 (氏名), M8 (Step.3で取得したShachikuフォルダのリンク) を修正する。/ Edit cell I7 (your position), I8 (your name), and M8 (Link to the Shachiku folder obtained at Step.3).
1. 「ツール」メニューからスクリプトエディタを開き、LogPDF.gsのコードを書き入れる。/ Select 'Tools' in the menu and open the Script Editor. Then, copy the LogPDF.gs.
1. スクリプトエディタのメニューで「実行」を選択し、スクリプトをテストする。承認を求められるので「権限を確認」。/ Try "Run" in the script editor to test.　You'll be asked permission.
![権限を確認](https://github.com/kamenoseiji/Shachiku/blob/main/images/Screen1.png)\

1.「このアプリはGoogleで確認されていません」と言われるので、リスクを理解してShachikuへ移動。/ Accept the risk and move to Shachiku in the popup window.
![確認](https://github.com/kamenoseiji/Shachiku/blob/main/images/Screen2.png)
1. Shachikuにアクセス許可を与える。/ Give Shachiku access permission
![access](https://github.com/kamenoseiji/Shachiku/blob/main/images/Screen3.png)
1. 運がよければShachikuフォルダにPDFが生成される。/ If you are lucky, it will generate a PDF in the Shachiku folder.

# 報告書作成の都度 / Every time to make a report
1. 事務から送られる研究業務日誌を、2_Shachiku_202101.xlsxの2_Shachiku_202101シートに書き入れる / Add your work log that NAOJ admin send you into 2_Shachiku_202101 sheet.
1. 2_Shachiku_202101シートのEカラムに、在宅勤務の記録を書き入れる。/ Enter your work-at-home activities in E column of the 2_Shachiku_202101 sheet.
1. 報告書ひな形シートのセルM9とM10に、報告書を作成する期間を指定する。/ Enter the period to report into cells M9 and M10 of the 報告書ひな形 sheet.
1. スクリプトエディタのメニューで「実行」して報告書PDFを作成する。/ "Run" in the script editor to generate a PDF in the Shachiku folder.



