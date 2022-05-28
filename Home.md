<Window>    
        Title="Sözler" Height="600" Width="640"> 
    <StackPanel> 
        <TextBlock Text="Bir şair giriniz" FontWeight="Bold" Margin="2,2,2,2"/> 
        <TextBox x:Name="txtSair" Text="Mevlana" Margin="2,2,2,2" FontWeight="Bold"/> 
        <Button x:Name="btnFindSair" Content="Sözlerine Bak" Margin="2,2,2,2" Width="120" HorizontalAlignment="Right" Click="btnFindSair_Click"/> 
        <StackPanel Orientation="Horizontal" DataContext="{Binding}" x:Name="panelAlbums"> 
            <ListBox x:Name="lstAlbums" Width="310" ItemsSource="{Binding}" IsSynchronizedWithCurrentItem="True" Height="200"> 
                <ListBox.ItemTemplate> 
                    <DataTemplate> 
                        <StackPanel> 
                            <TextBlock Text="{Binding Path=Name}"/> 
                            <TextBlock Text="{Binding Path=Year}"/> 
                        </StackPanel> 
                    </DataTemplate> 
                </ListBox.ItemTemplate> 
            </ListBox> 
            <ListBox x:Name="lstAlbumSongs" SelectionChanged="lstAlbumSongs_SelectionChanged" Width="310" Height="200" ItemsSource="{Binding Path=Songs}"/>            
        </StackPanel> 
        <TextBlock x:Name="txtLyric"/> 
    </StackPanel> 
</Window>