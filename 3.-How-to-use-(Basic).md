# Basic use

1. First, create an ItemsControl with a Canvas as ItemsPanel template

                <ItemsControl >
                    <ItemsControl.ItemsPanel>
                        <ItemsPanelTemplate>
                            <Canvas />
                        </ItemsPanelTemplate>
                    </ItemsControl.ItemsPanel>
                </ItemsControl>

2. Secondly, define a Layout attached to the previous created ItemsControl

                <ItemsControl >
                    <bc:Canvas.Layout>
                        <bc:Layout xMax="8" yMax="8" />
                    </bc:Canvas.Layout>
                    <ItemsControl.ItemsPanel>
                        <ItemsPanelTemplate>
                            <Canvas />
                        </ItemsPanelTemplate>
                    </ItemsControl.ItemsPanel>
                </ItemsControl>

3. Third, create an Visual object and define its business dimensions and positions

                    <Border Background="Blue" 
                        bc:Canvas.X="1" bc:Canvas.Y="0"
                        bc:Canvas.W="2" bc:Canvas.H="5" />
                    
