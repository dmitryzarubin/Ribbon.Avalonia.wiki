# Ribbon Menu Overview

The Ribbon Menu is a component that enhances the structure of the ribbon, providing access to functionalities that are not frequently used or require a more complex representation than simple ribbon elements. It consists of three types of items:

1. **Button**: Represents an actionable item that the user can click to perform a command.
2. **Separator**: A visual divider that groups related items within the menu, enhancing clarity and organization.
3. **Tab**: Designed for displaying complex views or dialogs. For example, using a tab, you can display a list of recently opened documents or a complex print dialog.

All menu items can be placed either at the top or bottom of the menu.

## 1. Ribbon Menu Button Item

The `RibbonMenuButtonItem` class represents a button in the Ribbon Menu. It can have an icon and can be placed either at the top or bottom of the menu.

### Example XAML

```xml
<RibbonMenuButtonItem Icon="{StaticResource ButtonIcon}" 
                      Placement="Top" 
                      Content="Open"/>
```

## 2. Ribbon Menu Separator
The `RibbonMenuSeparator` class is a visual divider used to separate related items within the Ribbon Menu.

### Example XAML
```xml
<RibbonMenuSeparator Placement="Top" />
```

## 3. Ribbon Menu Tab Item
   The `RibbonMenuTabItem` class represents a tab in the Ribbon Menu. It is designed for displaying complex views or dialogs. Below is an example where the control pane shows a list of recently opened documents.

### Example XAML
```xml
<RibbonMenuTabItem
    Icon="{StaticResource TabIcon}"
    ControlPane="{StaticResource RecentDocumentsControlPane}"
    ControlPaneData="{Binding RecentDocumentsViewModel}"
    Placement="Bottom"
    Content="Open" />
```
### Control Pane Example
Here’s an example of what the RecentDocumentsControlPane might look like:

```xml
<ControlTemplate x:Key="RecentDocumentsControlPane">
    <StackPanel>
        <TextBlock Text="Recently Opened Documents" FontWeight="Bold" FontSize="16" Margin="5" />
        <ListBox ItemsSource="{Binding RecentDocuments}">
            <ListBox.ItemTemplate>
                <DataTemplate>
                    <StackPanel Orientation="Horizontal">
                        <TextBlock Text="{Binding Name}" Margin="5" />
                        <Button Content="Open" Command="{Binding OpenCommand}" CommandParameter="{Binding}" />
                    </StackPanel>
                </DataTemplate>
            </ListBox.ItemTemplate>
        </ListBox>
    </StackPanel>
</ControlTemplate>
```

# Complete XAML Layout Example
Here’s a complete example of a Ribbon layout that includes the Ribbon Menu:

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Ribbon Example" 
        Width="800" 
        Height="600">
    <Grid>
        <Ribbon>
            <Ribbon.Menu>
                <RibbonMenu>
                    
                    <RibbonMenuButtonItem Icon="{StaticResource ButtonIcon}" Placement="Top">
                        <TextBlock Text="Open" />
                    </RibbonMenuButtonItem>
                    
                    <RibbonMenuSeparator Placement="Top" />
                    
                    <RibbonMenuTabItem Icon="{StaticResource TabIcon}" ControlPane="{StaticResource RecentDocumentsControlPane}" ControlPaneData="{Binding MyData}" Placement="Bottom">
                        <TextBlock Text="Recent Documents" />
                    </RibbonMenuTabItem>
                    
                </RibbonMenu>
            </Ribbon.Menu>
        </Ribbon>
    </Grid>
</Window>
```