# Column with images
```xml
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
	     xmlns:sam="clr-namespace:DataGridSam;assembly=DataGridSam"
	     x:Class="Sample.Views.TestView">
    <StackLayout>
        <sam:DataGrid ItemsSource="{Binding Items}"
                      HeaderBackgroundColor="#DDD">

            <!--Photo-->
            <sam:DataGridColumn Title="Photo"
                                Width="90">
                <sam:DataGridColumn.CellTemplate>
                    <DataTemplate>
                        <Image Source="{Binding PhotoUrl}"
                               Aspect="AspectFill"/>
                    </DataTemplate>
                </sam:DataGridColumn.CellTemplate>
            </sam:DataGridColumn>

            <!--Name-->
            <sam:DataGridColumn Title="Name" 
                                Width="1*">
                <sam:DataGridColumn.CellTemplate>
                    <DataTemplate>
                        <StackLayout Padding="10" Spacing="0">
                            <Label Text="{Binding Name}"
                                    TextColor="Black"
                                    FontAttributes="Bold"/>
                            <Label Text="{Binding Family}"
                                    TextColor="Black"/>
                        </StackLayout>
                    </DataTemplate>
                </sam:DataGridColumn.CellTemplate>
            </sam:DataGridColumn>
            <!--Role-->
            <sam:DataGridColumn Title="Famous role"
                                PropertyName="FamousRole"
                                IsVisible="True"
                                Width="1*"/>
            <!--Description-->
            <sam:DataGridColumn Title="Description" 
                                PropertyName="Description"
                                Width="2*"/>
            
        </sam:DataGrid>
    </StackLayout>
</ContentPage>
```
![1](https://github.com/scriptBoris/DataGridSam/blob/master/Screenshots/ImagesDemo/droid.png)![2](https://github.com/scriptBoris/DataGridSam/blob/master/Screenshots/ImagesDemo/uwp.png)



# Auto calc numbers
```xml
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
		     xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
		     xmlns:sam="clr-namespace:DataGridSam;assembly=DataGridSam"
		     x:Class="Sample.Views.TestView">
    <StackLayout>
        <sam:DataGrid ItemsSource="{Binding Items}">
            <sam:DataGrid.Columns>
                <sam:DataGridColumn Title="#" 
                                    PropertyName="PositionNumber"
                                    Width="40"/>
                <sam:DataGridColumn Title="Name" 
                                    PropertyName="Name"
                                    Width="2*"/>
                <sam:DataGridColumn Title="Price" 
                                    PropertyName="Price"
                                    Width="1*"
                                    HorizontalTextAlignment="End"/>
                <sam:DataGridColumn Title="Weight" 
                                    PropertyName="Weight"
                                    Width="1*"/>
            </sam:DataGrid.Columns>
        </sam:DataGrid>
    </StackLayout>
</ContentPage>
```