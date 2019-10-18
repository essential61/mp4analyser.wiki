## Adding New Box Classes


    `class <BoxType>Box(<Mp4Box|Mp4FullBox>):`

        `def __init__(self, fp, header, parent):`
            `super().__init__(fp, header, parent)`
            `try:`
                `# At the point of entry into the try-block, the pointer fp will` 
                `# be pointing to the start of the box payload`
                `# i.e. immediately after the header (and version + flag information if derived from FullBox)`
                `# replace the pass statement with statements that actually read the data`
                `# e.g. self.box_info['my_field'] = read_u32(fp)`
                `pass`
            `finally:`
                `fp.seek(self.start_of_box + self.size)`

and inside the `def box_factory(fp, header, parent):` function in the same file as the class definition.

    `elif header.type == '<boxtype>':`
        `the_box = <Boxtype>Box(fp, header, parent)`

