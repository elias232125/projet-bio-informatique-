import math
import random
import matplotlib.pyplot as plt


def read_csv_file(file_path, separator):
    """
    Read the input CSV file and return the list of data rows.
    Each row is a list of strings (one string per column).
    The header line is skipped.
    """
    rows = []
    fd = open(file_path, 'r')
    # Skip the header line
    line = fd.readline()
    line = fd.readline()
    while line != '':
        line = line.replace('\n', '')
        # Ignore empty lines
        if line != '':
            data = line.split(separator)
            rows.append(data)
        line = fd.readline()
    fd.close()
    return rows


def compute_log10(counts):
    """
    Return the log10 of the bacteria counts (0.0 if counts is not positive).
    """
    result = 0.0
    if counts > 0:
        result = math.log10(counts)
    return result


def filter_fecal_data(rows):
    """
    Keep only the fecal samples (sample_site = Colon).
    Return a list of [mouse_id, treatment, experimental_day, log10_counts].
    """
    fecal_data = []
    for data in rows:
        site = data[8].lower()
        if site == 'colon' or site == 'fecal':
            mouse_id = data[1]
            treatment = data[2]
            exp_day = int(data[5])
            counts = float(data[9])
            fecal_data.append([mouse_id, treatment, exp_day, compute_log10(counts)])
    return fecal_data


def filter_organ_data(rows, organ_name, sacrifice_age):
    """
    Keep only the samples of the wanted organ (caecum or ileum)
    taken at the sacrifice age of the mice (21 days).
    Return a list of [treatment, log10_counts].
    """
    organ_data = []
    for data in rows:
        site = data[8].lower()
        age = int(data[6])
        if site == organ_name and age == sacrifice_age:
            treatment = data[2]
            counts = float(data[9])
            organ_data.append([treatment, compute_log10(counts)])
    return organ_data


def write_csv_file(file_path, separator, header, rows):
    """
    Write a CSV file: one header line, then one line per row.
    """
    fd = open(file_path, 'w')
    fd.write(separator.join(header) + '\n')
    for row in rows:
        text_values = []
        for value in row:
            text_values.append(str(value))
        fd.write(separator.join(text_values) + '\n')
    fd.close()


def sort_numbers(values):
    """
    Return a new list with the numbers sorted in increasing order
    (insertion sort).
    """
    sorted_values = []
    for value in values:
        i = 0
        while i < len(sorted_values) and sorted_values[i] < value:
            i = i + 1
        sorted_values.insert(i, value)
    return sorted_values


def get_minimum(values):
    """
    Return the smallest number of a list.
    """
    minimum = values[0]
    for value in values:
        if value < minimum:
            minimum = value
    return minimum


def get_maximum(values):
    """
    Return the biggest number of a list.
    """
    maximum = values[0]
    for value in values:
        if value > maximum:
            maximum = value
    return maximum


def get_mean(values):
    """
    Return the mean of a list of numbers.
    """
    total = 0.0
    for value in values:
        total = total + value
    return total / len(values)


def compute_daily_stats(fecal_data, treatment):
    """
    For one treatment group, compute for each experimental day
    the minimum, maximum and mean of the log10 counts.
    Return a tuple (days, min_values, max_values, mean_values).
    """
    # Find all the different days of this group
    days = []
    for row in fecal_data:
        if row[1].lower() == treatment.lower():
            if not (row[2] in days):
                days.append(row[2])
    days = sort_numbers(days)

    min_values = []
    max_values = []
    mean_values = []
    for day in days:
        # Get all the values of this group for this day
        day_values = []
        for row in fecal_data:
            if row[1].lower() == treatment.lower() and row[2] == day:
                day_values.append(row[3])
        min_values.append(get_minimum(day_values))
        max_values.append(get_maximum(day_values))
        mean_values.append(get_mean(day_values))

    return (days, min_values, max_values, mean_values)


def draw_group_area(axes, fecal_data, treatment, color):
    """
    Draw the area between the min and max curves of one treatment group,
    and the mean curve of this group.
    """
    (days, min_values, max_values, mean_values) = compute_daily_stats(fecal_data, treatment)
    if len(days) > 0:
        axes.fill_between(days, min_values, max_values, color=color, alpha=0.18)
        axes.plot(days, min_values, color=color, alpha=0.3, linewidth=0.8, label=treatment)
        axes.plot(days, max_values, color=color, alpha=0.3, linewidth=0.8)
        axes.plot(days, mean_values, color='gray', linestyle='--', alpha=0.7, linewidth=0.6)


def plot_fecal_graph(fecal_data, image_path):
    """
    Create the fecal graph (one area per treatment group) and save it.
    """
    figure, axes = plt.subplots()
    draw_group_area(axes, fecal_data, 'Antibiotic', 'red')
    draw_group_area(axes, fecal_data, 'Placebo', 'blue')

    axes.set_title('Fecal live bacteria', fontsize=16)
    axes.set_xlabel('Washout day', fontsize=12)
    axes.set_ylabel('log10(live bacteria/wet g)', fontsize=12)
    axes.grid(color='gray', linestyle='--', linewidth=1)
    figure.legend(loc='right')
    figure.savefig(image_path, dpi=300)
    plt.show()


def get_group_values(organ_data, treatment):
    """
    Return the list of the log10 counts of one treatment group.
    """
    values = []
    for row in organ_data:
        if row[0].lower() == treatment.lower():
            values.append(row[1])
    return values


def get_jitter_positions(center, number):
    """
    Return 'number' x positions randomly spread around 'center',
    so that the samples do not overlap on the graph.
    """
    positions = []
    for i in range(number):
        positions.append(center + (random.random() - 0.5) * 0.2)
    return positions


def plot_organ_boxplot(organ_data, title, image_path):
    """
    Create the boxplot of one organ (placebo on the left, antibiotic
    on the right), display each sample as a point, and save it.
    """
    placebo_values = get_group_values(organ_data, 'Placebo')
    abx_values = get_group_values(organ_data, 'Antibiotic')

    figure, axes = plt.subplots()

    if len(placebo_values) > 0 and len(abx_values) > 0:
        # Boxes: index 0 = placebo (blue), index 1 = antibiotic (red)
        boxes = axes.boxplot([placebo_values, abx_values], positions=[1, 2],
                             widths=0.15, patch_artist=True, showfliers=False)
        colors = ['blue', 'red']
        for i in range(len(boxes['boxes'])):
            boxes['boxes'][i].set_facecolor(colors[i])
            boxes['boxes'][i].set_edgecolor(colors[i])
            boxes['boxes'][i].set_alpha(0.25)
            boxes['medians'][i].set_color('gray')
        for line in boxes['whiskers'] + boxes['caps']:
            line.set_color('gray')

    # Samples
    axes.scatter(get_jitter_positions(2, len(abx_values)), abx_values,
                 color='red', alpha=0.25, s=40, label='ABX')
    axes.scatter(get_jitter_positions(1, len(placebo_values)), placebo_values,
                 color='blue', alpha=0.25, s=40, label='Placebo')

    axes.set_title(title, fontsize=16)
    axes.set_xlabel('Treatment', fontsize=12)
    axes.set_ylabel('log10(live bacteria/wet g)', fontsize=12)
    axes.set_xticks([1, 2])
    axes.set_xticklabels(['', ''])
    axes.set_xlim(0.5, 2.5)
    axes.grid(color='gray', linestyle='--', linewidth=1)
    figure.legend(loc='right')
    figure.savefig(image_path, dpi=300)
    plt.show()


def main():
    """
    Main program: read the input file, filter the data,
    write the 3 CSV files and create the 3 graphs.
    """
    separator = ';'
    sacrifice_age = 21

    file_name = input("Name of the CSV file in the 'input' folder (ex: data_small.csv): ")
    rows = read_csv_file('input/' + file_name, separator)
    print(f"{len(rows)} data lines read in input/{file_name}")

    # Filter the data
    fecal_data = filter_fecal_data(rows)
    cecal_data = filter_organ_data(rows, 'caecum', sacrifice_age)
    ileal_data = filter_organ_data(rows, 'ileum', sacrifice_age)

    # Write the filtered data
    write_csv_file('output/fecal_data.csv', separator,
                   ['mouse_ID', 'treatment', 'experimental_day', 'log10_live_bacteria_per_wet_g'],
                   fecal_data)
    write_csv_file('output/cecal_data.csv', separator,
                   ['treatment', 'log10_live_bacteria_per_wet_g'], cecal_data)
    write_csv_file('output/ileal_data.csv', separator,
                   ['treatment', 'log10_live_bacteria_per_wet_g'], ileal_data)

    # Create the graphs
    plot_fecal_graph(fecal_data, 'images/fecal_live_bacteria.png')
    plot_organ_boxplot(cecal_data, 'Cecal live bacteria', 'images/cecal_live_bacteria.png')
    plot_organ_boxplot(ileal_data, 'Ileal live bacteria', 'images/ileal_live_bacteria.png')

    print("Done: CSV files in 'output', images in 'images'.")


main()
