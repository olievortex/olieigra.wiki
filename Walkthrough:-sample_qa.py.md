Let's learn through an example.

We scan a directory for zip files and IGRA2 files. If an IGRA2 file is found, it performs an analysis on the data and writes a new file. This is an excerpt of data from the final output. It summarizes every observation that was taken on or after 1/1/2000. The summary includes a flag as to whether there is a surface observation free from data problems. It then counts the number of valid samples taken, where the geopotential height of the sample was less than 10000 meters. 

id | effective_date | hour | has_surface | usable_count
-- | -- | -- | -- | --
USM00074646 | 1/1/2000 | 0 | 1 | 0
USM00074646 | 1/1/2000 | 6 | 1 | 0
USM00074646 | 1/3/2000 | 11 | 1 | 0
USM00074646 | 1/3/2000 | 21 | 1 | 0

# Source
The source code is located in the root of the repository: sample_qa.py

# Import statement
Of course we need a few modules for our processing. After using pip to install the package, it can be referenced with a simple import. See the README.md file in the repository root for instructions on how to do this.

    import math
    import os
    from datetime import datetime
    import olieigra

# Implement Callbacks class
We must define our callbacks. To do this, we override the default callbacks in the olieigra.Callbacks class. Do not use the default callbacks! They do nothing.

## Create a class inheriting from olieigra.Callbacks
Python is an object oriented language. The class statement tells Python we want to inherit from the olieigra.Callbacks class. We initialize the base class using the super() command. We then set some default states.

    class QualityAnalysis(olieigra.Callbacks):
        def __init__(self, dst_path: str, min_effective_date: datetime):
            super().__init__()
            self.min_effective_date = min_effective_date
            self.dst_path = dst_path
            self.filename = ""
            self.filtered = 0
            self.writer = None

## Override the start_file callback
This is called every time olieigra discovers a file when it crawls through the directory and within the zip archives. We need to decide if the file is an IGRA2 file. We want to skip the file if it has already been processed. We reset the state, open a temp file for writing, and write a header row.

        def start_file(self, filename: str) -> bool:
            """Decide if we want to process the file. If so, reset state and start writing to a
            temporary file."""

            # An IGRA2 file should end with -data.txt
            if not filename.endswith('-data.txt'):
                print(f'Skipping {filename}. Not sure what to do with it.')
                return False

            # Set the desired destination filename
            dst_filename = f'{self.dst_path}/{filename}'
            dst_filename = dst_filename.replace("-data.txt", "-data-qa.csv")

            # Skip this file if it has already been processed
            if os.path.exists(dst_filename):
                print(f'Skipping {filename}. Destination file already exists.')
                return False

            # If we got here, we are going to process the file
            print(f'Processing {filename}.')

            # Write to a temp file
            self.filename = dst_filename.replace('-data-qa.csv', '-data-qa.partial.csv')
            self.writer = open(self.filename, 'w', encoding='UTF-8')

            # Reset the filtered record count
            self.filtered = 0

            # Write the header row
            self.writer.write('id,effective_date,hour,has_surface,usable_count\n')

            # Tell olieigra to continue processing the file
            return True

## Override the finish_file callback
When all the processing is complete, this callback is executed. We close the temp file, rename it, and provide some user feedback.

        def finish_file(self, headers: int, rows: int):
            """File processing is complete. Clean up and provide user feedback."""

            # Close the temporary file
            self.writer.close()

            # Rename the temporary file
            dst_renamed = self.filename.replace('.partial.csv', '.csv')
            os.rename(self.filename, dst_renamed)

            # Calculate the number of records written
            loaded = headers - self.filtered

            # Provide feedback to the user
            print(f" Read {headers} headers, {rows} lines. Filtered {self.filtered}. " +
                  f"Wrote {loaded} records.")

## Override the parse_header callback
Olieigra calls this callback every time it encounters a header record. The return value allows us to decide if we want to
process the associated body records. We can implement complex business logic based on the header record values. In our example, we want to skip records that are older than a specific date.

        def parse_header(self, header: olieigra.HeaderModel) -> bool:
            """Transform the header record and start writing a record"""

            # Combine the separate fields into a date
            effective_date = datetime(header.year, header.month, header.day)

            # Skip the record if it is too old
            if effective_date < self.min_effective_date:
                self.filtered += 1
                return False

            # Start writing a line to the temp file
            self.writer.write(f'{header.id},{effective_date:%Y-%m-%d},{header.hour},')

            # Tell olieigra to process the body associated with this header
            return True

## Override the parse_body callback
Assuming we returned True from the prior parse_header callback, all the associated body records are parsed and compiled into a list. We can then process and transform the data in the list. In our example, we count "usable" records based on some business logic, and determine if there is a valid "surface" record.

        def parse_body(self, body: list[olieigra.BodyModel]):
            """Perform some analytics and finish writing a record"""

            # Initialize
            usable_count = 0
            surface_nan = 1

            # Iterate through each record in the body
            for item in body:
                # We don't care about non-pressure records
                if item.type[0] == '3':
                    continue

                # We don't care about records higher than 10km
                if item.gph > 10000:
                    continue

                # We don't care about records that contain a NaN value
                if math.isnan(item.dpdp) | math.isnan(item.rh) | math.isnan(item.temp) | \
                        math.isnan(item.wdir) | math.isnan(item.wspd) | math.isnan(item.gph):
                    continue

                # Flag when we find a surface record
                if item.type == '21':
                    surface_nan = 0

                # If we got here, the record is usable
                usable_count += 1

            # Finish writing the record in the temporary file
            self.writer.write(f'{surface_nan},{usable_count}\n')

# Implement the main program
Now that we have defined our callbacks within the QualityAnalysis class, we can set up olieigra and begin crawling a folder.

    # Constants to our source and destination folders
    SRC_PATH = 'C:/Users/oliev/Downloads'
    DST_PATH = 'C:/Users/oliev/Downloads/silver'

    # Set up for processing
    callbacks = QualityAnalysis(DST_PATH, datetime(2000, 1, 1))
    reader = olieigra.Reader(callbacks=callbacks)
    crawler = olieigra.Crawler(reader=reader)

    # Crawl and process files
    crawler.crawl(SRC_PATH)

We then execute the Python script and view the results. Here is a sample output:

    (olieigra_test) C:\Users\oliev\source\repos\olieigra>python.exe sample_qa.py
    Skipping desktop.ini. Not sure what to do with it.
    Skipping igra2-data-format.txt. Not sure what to do with it.
    Skipping igra2-list-format.txt. Not sure what to do with it.
    Skipping igra2-station-list.txt. Not sure what to do with it.
    Skipping silver. Not sure what to do with it.
    Processing USM00072649-data.txt.
     Read 26325 headers, 3571808 lines. Filtered 9224. Wrote 17101 records.
    Processing USM00072747-data.txt.
     Read 60989 headers, 4735604 lines. Filtered 44039. Wrote 16950 records.
    Processing USM00074646-data.txt.
     Read 25348 headers, 2342856 lines. Filtered 0. Wrote 25348 records.