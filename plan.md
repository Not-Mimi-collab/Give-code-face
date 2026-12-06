BEGIN

    INPUT first_course_name
    INPUT first_course_score

    IF first_course_score < 0 OR first_course_score > 100 THEN
        DISPLAY "Invalid score"

    ELSE
        IF first_course_score >= 90 THEN
            DISPLAY "A"
        ELSE IF first_course_score >= 80 THEN
            DISPLAY "B"
        ELSE IF first_course_score >= 70 THEN
            DISPLAY "C"
        ELSE
            DISPLAY "U"
        END IF
    END IF


    INPUT second_course_name
    INPUT second_course_score

    IF second_course_score < 0 OR second_course_score > 100 THEN
        DISPLAY "Invalid score"

    ELSE
        IF second_course_score >= 90 THEN
            DISPLAY "A"
        ELSE IF second_course_score >= 80 THEN
            DISPLAY "B"
        ELSE IF second_course_score >= 70 THEN
            DISPLAY "C"
        ELSE
            DISPLAY "U"
        END IF
    END IF


    INPUT third_course_name
    INPUT third_course_score

    IF third_course_score < 0 OR third_course_score > 100 THEN
        DISPLAY "Invalid score"

    ELSE
        IF third_course_score >= 90 THEN
            DISPLAY "A"
        ELSE IF third_course_score >= 80 THEN
            DISPLAY "B"
        ELSE IF third_course_score >= 70 THEN
            DISPLAY "C"
        ELSE
            DISPLAY "U"
        END IF
    END IF


    total = first_course_score + second_course_score + third_course_score

    DISPLAY total

    average = total / 3

    DISPLAY average

    IF average > 60 THEN
        DISPLAY "You pass the semester"
    ELSE
        DISPLAY "You fail the semester"
    END IF

END