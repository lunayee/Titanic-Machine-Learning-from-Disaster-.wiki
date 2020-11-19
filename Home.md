Welcome to the Titanic-Machine-Learning-from-Disaster- wiki!
匯入資料
匯入資料
透過 pandas 匯入訓練集與測試集資料，並利用 shape 得知資料的維度：

訓練集有 891 筆資料、12 個特徵欄位；

測試集有 418 筆資料、11 個特徵欄位；其中，訓練集較測試集多了判別乘客罹難或生還的特徵欄位 Survived，0 表示罹難者，1 表示生還者。

`df_train = pd.read_csv('train.csv')
df_test = pd.read_csv('test.csv')
submit = pd.read_csv('gender_submission.csv')`

`print( f'train {df_train.shape}' )
display( df_train.head() )`

`print( f'\ntest {df_test.shape}' )
display( df_test.head() )`